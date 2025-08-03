<!-- WorkflowCard.vue -->
<template>
    <div class="workflow-card">
      <img :src="workflow.image" alt="Workflow Image" />
      <div class="workflow-info">
        <h3>{{ workflow.title }}</h3>
        <p>{{ workflow.description }}</p>
        <div class="details">
          <span>Author: {{ workflow.author }}</span>
          <span>Created: {{ workflow.created }}</span>
          <span>Modified: {{ workflow.modified }}</span>
          <span>Total Runs: {{ workflow.totalRuns }}</span>
        </div>
      </div>
    </div>
  </template>
  
  <script lang="ts" setup>
  defineProps({
    workflow: {
      type: Object,
      required: true
    }
  });
  </script>
  
  <style scoped>
  .workflow-card {
    background-color: #1a1f29;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
  }
  
  .workflow-card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
  }
  
  .workflow-info {
    padding: 20px;
  }
  
  .workflow-info h3 {
    margin: 0 0 10px;
  }
  
  .workflow-info p {
    margin: 0 0 10px;
    color: #b0b3c0;
  }
  
  .details {
    display: flex;
    justify-content: space-between;
    color: #b0b3c0;
  }
  </style>