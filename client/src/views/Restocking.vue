<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Allocate your budget to high-demand items</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget Slider Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Available Budget</h3>
        </div>
        <div class="budget-section">
          <div class="budget-display">${{ budget.toLocaleString() }}</div>
          <input
            type="range"
            class="budget-slider"
            :min="0"
            :max="maxBudget"
            :step="500"
            v-model.number="budget"
          />
          <div class="budget-summary">
            {{ selectedItems.length }} items selected &middot; ${{ totalSelectedCost.toLocaleString() }} total cost
          </div>
        </div>
      </div>

      <!-- Success Banner -->
      <div v-if="orderSuccess" class="success-banner">
        Order {{ orderNumber }} submitted &mdash; estimated delivery in 14 days
      </div>

      <!-- Recommendations Table Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Restock</h3>
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>Item Name</th>
                <th>SKU</th>
                <th>Trend</th>
                <th>Forecasted Demand</th>
                <th>Current Stock</th>
                <th>Restock Qty</th>
                <th>Unit Cost</th>
                <th>Total Cost</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.item_sku"
                :class="{ 'row-over-budget': !isSelected(item) }"
              >
                <td>{{ item.item_name }}</td>
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>
                  <span :class="['badge', getTrendClass(item.trend)]">
                    {{ item.trend }}
                  </span>
                </td>
                <td>{{ item.forecasted_demand }}</td>
                <td>{{ item.current_stock }}</td>
                <td>{{ item.restock_quantity }}</td>
                <td>${{ item.unit_cost.toLocaleString() }}</td>
                <td><strong>${{ item.total_cost.toLocaleString() }}</strong></td>
                <td>
                  <span v-if="isSelected(item)" class="badge success">Selected</span>
                  <span v-else class="badge info">Over Budget</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Place Order Button -->
        <div class="order-action">
          <button
            class="place-order-btn"
            :disabled="selectedItems.length === 0 || placing"
            @click="placeOrder"
          >
            {{ placing ? 'Placing Order...' : 'Place Order' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const recommendations = ref([])
    const budget = ref(0)
    const placing = ref(false)
    const orderSuccess = ref(false)
    const orderNumber = ref('')

    // Max slider value = sum of all total_cost across recommendations
    const maxBudget = computed(() =>
      recommendations.value.reduce((sum, i) => sum + i.total_cost, 0)
    )

    // Greedy fill: iterate recommendations (sorted by forecasted_demand desc from backend),
    // accumulate items while remaining budget allows
    const selectedItems = computed(() => {
      let remaining = budget.value
      return recommendations.value.filter(item => {
        if (item.total_cost <= remaining) {
          remaining -= item.total_cost
          return true
        }
        return false
      })
    })

    const totalSelectedCost = computed(() =>
      selectedItems.value.reduce((sum, i) => sum + i.total_cost, 0)
    )

    // Initialize budget to maxBudget/2 once data loads
    watch(recommendations, (newVal) => {
      if (newVal.length > 0 && budget.value === 0) {
        const total = newVal.reduce((sum, i) => sum + i.total_cost, 0)
        budget.value = Math.round(total / 2 / 500) * 500
      }
    })

    const isSelected = (item) => {
      return selectedItems.value.some(s => s.item_sku === item.item_sku)
    }

    const getTrendClass = (trend) => {
      if (trend === 'increasing') return 'success'
      if (trend === 'decreasing') return 'danger'
      return 'info'
    }

    const loadRecommendations = async () => {
      try {
        loading.value = true
        error.value = null
        recommendations.value = await api.getRestockingRecommendations()
      } catch (err) {
        error.value = 'Failed to load restocking recommendations: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (selectedItems.value.length === 0 || placing.value) return
      try {
        placing.value = true
        orderSuccess.value = false
        const payload = {
          items: selectedItems.value.map(i => ({
            sku: i.item_sku,
            name: i.item_name,
            quantity: i.restock_quantity,
            unit_cost: i.unit_cost
          })),
          total_value: totalSelectedCost.value
        }
        const result = await api.placeRestockingOrder(payload)
        orderNumber.value = result.order_number
        orderSuccess.value = true
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
      } finally {
        placing.value = false
      }
    }

    onMounted(loadRecommendations)

    return {
      loading,
      error,
      recommendations,
      budget,
      maxBudget,
      selectedItems,
      totalSelectedCost,
      placing,
      orderSuccess,
      orderNumber,
      isSelected,
      getTrendClass,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-section {
  padding: 0.5rem 0;
}

.budget-display {
  font-size: 2.5rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
  margin-bottom: 1rem;
}

.budget-slider {
  width: 100%;
  height: 6px;
  accent-color: #2563eb;
  cursor: pointer;
  margin-bottom: 0.75rem;
}

.budget-summary {
  font-size: 0.938rem;
  color: #64748b;
  font-weight: 500;
}

.row-over-budget {
  opacity: 0.4;
}

.order-action {
  display: flex;
  justify-content: flex-end;
  padding-top: 1.25rem;
  border-top: 1px solid #e2e8f0;
  margin-top: 1rem;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.625rem 1.5rem;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 1rem 1.25rem;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 500;
  margin-bottom: 1.25rem;
}
</style>
