<template>
  <div class="zy-section-header">
    <span class="title-num">{{ titleNum }}</span>
    <h2 class="title">{{ title }}</h2>
  </div>
</template>

<script setup>
defineProps({
  title: {
    type: String,
    default: ''
  },
  titleNum: {
    type: String,
    default: '01'
  }
})
</script>

<style lang="scss" scoped>
.zy-section-header {
  display: flex;
  align-items: center;
  margin: 2rem 0 1rem;
  
  .title-num {
    font-size: 3rem;
    font-weight: bold;
    color: #1890ff;
    opacity: 0.3;
    margin-right: 1rem;
    font-family: "Baskerville Old Face";
  }
  
  .title {
    font-size: 1.5rem;
    font-weight: bold;
    margin: 0;
    color: #333;
  }
}
</style>
