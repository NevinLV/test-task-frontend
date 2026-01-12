<script setup>
import {first_list, second_list} from "./data.js";
import MultiSelect from "./components/MultiSelect.vue";
import SingleSelect from "./components/SingleSelect.vue";

</script>

<template>
  <div class="page">
    <div class="list-section">
      <MultiSelect :items="first_list" :limit="6"/>
      <SingleSelect :items="second_list"/>
    </div>
  </div>

</template>

<style scoped>
.page{
  height: 100%;
  width: 100%;
  user-select: none
}
.list-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}
</style>
