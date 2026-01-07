<template>
  <div class="zy-works-section">
    <div class="works-list">
      <div 
        v-for="item in dataList" 
        :key="item._id" 
        class="work-item"
        :class="{ recommended: item.recommended }"
      >
        <div class="work-cover">
          <img :src="item.cover" :alt="item.title" />
          <span v-if="item.recommended" class="badge">推荐</span>
        </div>
        <div class="work-info">
          <h3 class="work-title">{{ item.title }}</h3>
          <p class="work-abstract">{{ item.abstract }}</p>
          <div class="work-meta">
            <span class="category">{{ item.category }}</span>
            <span class="framework">{{ item.framework }}</span>
          </div>
          <div class="work-links">
            <a :href="item.sourceUrl" target="_blank">
              <a-button type="primary" size="small">源码</a-button>
            </a>
            <a :href="item.demoUrl" target="_blank">
              <a-button size="small">演示</a-button>
            </a>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  dataList: {
    type: Array,
    default: () => []
  }
})
</script>

<style lang="scss" scoped>
.zy-works-section {
  .works-list {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1.5rem;
    padding: 1rem 0;
  }

  .work-item {
    background: #fff;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    transition: transform 0.3s, box-shadow 0.3s;

    &:hover {
      transform: translateY(-4px);
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
    }

    &.recommended {
      border: 2px solid #1890ff;
    }
  }

  .work-cover {
    position: relative;
    width: 100%;
    height: 180px;
    overflow: hidden;

    img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .badge {
      position: absolute;
      top: 10px;
      right: 10px;
      background: #1890ff;
      color: #fff;
      padding: 2px 8px;
      border-radius: 4px;
      font-size: 12px;
    }
  }

  .work-info {
    padding: 1rem;

    .work-title {
      font-size: 1rem;
      font-weight: bold;
      margin: 0 0 0.5rem;
      color: #333;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .work-abstract {
      font-size: 0.85rem;
      color: #666;
      line-height: 1.5;
      display: -webkit-box;
      -webkit-line-clamp: 3;
      -webkit-box-orient: vertical;
      overflow: hidden;
      margin-bottom: 0.5rem;
      min-height: 60px;
    }

    .work-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 0.75rem;

      .category,
      .framework {
        font-size: 0.75rem;
        padding: 2px 6px;
        border-radius: 4px;
        background: #f0f0f0;
        color: #666;
      }

      .category {
        background: #e6f7ff;
        color: #1890ff;
      }
    }

    .work-links {
      display: flex;
      gap: 0.5rem;

      a {
        text-decoration: none;
      }
    }
  }
}
</style>
