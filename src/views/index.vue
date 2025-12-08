<template>
  <div class="p-2">
    <p>Drag to fill table</p>
    <table class="border border-gray-300 select-none">
      <tr v-for="(form, i) in data" :key="i" class="border-b border-gray-200">
        <td class="p-2">
          <input
            v-model="form.value"
            @mousedown="onMouseDown(i,form , 'value')"
            @mouseenter="onMouseEnter(i,form , 'value')"
            class="border rounded p-1 w-40 outline-none focus:border-blue-500  focus:cursor-cell"
            :class="activeRowIndex.some((item) => item.row === 'value' && item.col === i) ? 'bg-blue-200' : ''"
          />
        </td>
        <td class="p-2">
          <input
            v-model="form.value2"
            @mousedown="onMouseDown(i,form , 'value2')"
            @mouseenter="onMouseEnter(i,form , 'value2')"
            class="border rounded p-1 w-40 outline-none focus:border-blue-500  focus:cursor-cell"
            :class="activeRowIndex.some((item) => item.row === 'value2' && item.col === i) ? 'bg-blue-200' : ''"
          />
        </td>
      </tr>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";

const data = ref([
  { value: "", value2: "" },
  { value: "", value2: "" },
  { value: "", value2: "" },
  { value: "", value2: "" },
  { value: "", value2: "" },
]);


let isDragging = "";
let storedValue = "";

const activeRowIndex = ref([]);

const onMouseDown = (idx, form, row) => {
  isDragging = row;
  storedValue = form[row];
  if (!activeRowIndex.value.some((item) => item.row === row && item.col === idx)) {
    activeRowIndex.value = [...activeRowIndex.value, { row, col: idx }];
  }
  
};

const onMouseEnter = (idx, form, row) => {
  console.log(idx, form, row);
  
  if (isDragging === row) {
    form[row] = storedValue;
    if (!activeRowIndex.value.some((item) => item.row === row && item.col === idx)) {
      activeRowIndex.value = [...activeRowIndex.value, { row, col: idx }];
    }
  }
};

const onMouseUp = () => {
  isDragging = false;
};

// klik di area luar → hapus highlight
const clearActive = () => {
  activeRowIndex.value = [];
};

onMounted(() => {
  window.addEventListener("mouseup", onMouseUp);
  window.addEventListener("click", clearActive);
});
</script>

<style scoped>
table {
  user-select: none;
}
</style>
