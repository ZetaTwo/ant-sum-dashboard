<script setup lang="ts">
import { computed } from "vue";
import type { PeriodView } from "../api/types";
import { formatDistance, formatDuration } from "../format";

const props = defineProps<{ periods: PeriodView[] }>();

// Sets are numbered in order; the table lists the most recent first.
const rows = computed(() => {
  let sets = 0;
  return props.periods
    .map((period) => ({
      ...period,
      label: period.kind === "set" ? `Set ${++sets}` : "Rest",
    }))
    .reverse();
});
</script>

<template>
  <table>
    <thead>
      <tr>
        <th>Period</th>
        <th>Duration</th>
        <th>Distance</th>
      </tr>
    </thead>
    <tbody>
      <tr
        v-for="row in rows"
        :key="`${row.kind}-${row.started_at_ms}`"
        :class="{ rest: row.kind === 'rest' }"
      >
        <td>{{ row.label }}</td>
        <td>{{ formatDuration(row.ended_at_ms - row.started_at_ms) }}</td>
        <td>{{ formatDistance(row.distance_m) }}</td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped>
tr.rest {
  color: var(--color-muted);
}
</style>
