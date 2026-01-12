<script setup>
import {defineProps, ref} from 'vue'
import ItemsList from './ItemsList.vue'

const props = defineProps({
  items: {
    type: Array,
    default: () => []
  },
})

const selectedItem = ref(null)

function selectItem(item){
  selectedItem.value = item
}

function deleteItem(){
  selectedItem.value = null
}
</script>

<template>
  <div style="justify-items: end">
    <div class="single-view" @click="deleteItem">
          {{ selectedItem !== null ? selectedItem.name : "" }}
    </div>

    <ItemsList
        :items="props.items"
        @item-click="selectItem"
    />
  </div>
</template>

<style scoped>
.single-view{
  width: 430px;
  height: 150px;
  border: 1px solid #ffffff;
  margin-bottom: 20px;
  padding: 20px;
  font-size: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>