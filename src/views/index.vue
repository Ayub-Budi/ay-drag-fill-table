<template>
  <div @click="clearActive" class="p-2">
    <p>Drag to fill table</p>
    <table 
      class="border border-gray-300 select-none"
      @click.stop
    >
      <tr
        v-for="(row, i) in rows"
        :key="i"
        class="border-b border-gray-200"
      >
        <td class="p-2">
          <input
            v-model="row.value"
            @mousedown="onMouseDown(i, row)"
            @mouseenter="onMouseEnter(i, row)"
            class="border rounded p-1 w-40 outline-none"
            :class="{
              'border-blue-500 ring-2 ring-blue-300 cursor-cell': activeRowIndex === i
            }"
          />
        </td>
      </tr>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";

const rows = ref([
  { value: "" },
  { value: "" },
  { value: "" },
  { value: "" },
  { value: "" }
]);

let isDragging = false;
let storedValue = "";

const activeRowIndex = ref(null);

const onMouseDown = (idx, row) => {
  isDragging = true;
  storedValue = row.value;
  activeRowIndex.value = idx;
};

const onMouseEnter = (idx, row) => {
  if (isDragging) {
    row.value = storedValue;
    activeRowIndex.value = idx;
  }
};

const onMouseUp = () => {
  isDragging = false;
};

// klik di area luar → hapus highlight
const clearActive = () => {
  if (!isDragging) {
    activeRowIndex.value = null;
  }
};

onMounted(() => {
  window.addEventListener("mouseup", onMouseUp);
});
</script>

<style scoped>
table {
  user-select: none;
}
</style>
