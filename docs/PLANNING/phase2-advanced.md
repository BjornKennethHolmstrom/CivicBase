interface Producer extends User {
  producer_type: 'farm' | 'reko' | 'garden' | 'greenhouse';
  production_capacity: {
    category: 'vegetables' | 'meat' | 'dairy' | 'eggs';
    weekly_surplus: number; // kg
    harvest_calendar: Month[];
  };
  crisis_mode: boolean; // Activated during emergency
  transport_available: boolean; // Have tractor/truck
}

// Coordinator view shows aggregated data
interface FoodInventory {
  total_vegetables: number; // kg within radius
  total_protein: number;
  producers_active: number;
  transport_nodes: number;
}
```

**This is 2027 work, not 2026.**

