<script setup>
import {defineProps, ref} from 'vue'
import ItemsList from './ItemsList.vue'

const props = defineProps({
  items: {
    type: Array,
    default: () => []
  },
  limit: {
    type: Number,
    default: 1
  }
})

const selectedItems = ref([])

function selectItem(item){
  if (selectedItems.value.length < props.limit)
    selectedItems.value.push(item)
}

function deleteItem(index){
  selectedItems.value.splice(index, 1)
}
</script>

<template>
  <div>
    <div class="multi-view">
      <div class="selected-items-list">
        <div class="item" v-for="(item, index) of selectedItems" :key="index" @click="deleteItem(index)">
          {{ item.name }}
        </div>
      </div>

      <div class="counter">selected: {{selectedItems.length}}/{{props.limit}}</div>
    </div>
    <ItemsList
        :items="props.items"
        @item-click="selectItem"
    />
  </div>

</template>

<style scoped>
.item{
  width: 70px;
  height: 70px;
  border: 1px solid #ffffff;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: pointer;
  margin-right: 5px;
}

.multi-view{
  width: 460px;
  height: 150px;
  border: 1px solid #ffffff;
  margin-bottom: 20px;
  padding: 20px;
  position: relative;
  display: block;
}

.selected-items-list{
  display: flex;
}

.counter{
  position: absolute;
  bottom: 10px;
  width: calc(100% - 20px);
  text-align: center;
}
</style>