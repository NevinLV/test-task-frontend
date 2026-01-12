<script setup>
import { defineProps } from 'vue'

const props = defineProps({
  items: {
    type: Array,
    default: () => []
  },
})

const emit = defineEmits(['item-click'])

function handleClick(item) {
  emit('item-click', item)
}

</script>

<template>
  <div class="list">
    <div class="item" v-for="(item, index) of props.items" :key="index" @click="handleClick(item)">
      {{ item.name }}
    </div>
  </div>
</template>

<style scoped>
.item{
  width: 100px;
  height: 100px;
  border: 1px solid #ffffff;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: pointer;
}

.list{
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  border: 1px solid #ffffff;
  padding: 10px;
}

</style>