<template>
  <div>
    <AppHeader />
    
    <div class="min-h-screen flex items-center justify-center bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
      <div class="max-w-md w-full space-y-8 text-center">
        <div>
          <h1 class="text-9xl font-bold text-primary-600">404</h1>
          <h2 class="mt-6 text-3xl font-extrabold text-gray-900">
            Không tìm thấy trang
          </h2>
          <p class="mt-2 text-sm text-gray-600">
            Trang bạn đang tìm kiếm không tồn tại hoặc đã bị di chuyển.
          </p>
        </div>
        
        <div class="mt-8 space-y-4">
          <router-link to="/">
            <BaseButton variant="primary" size="lg" full-width>
              Về trang chủ
            </BaseButton>
          </router-link>
          
          <router-link to="/books">
            <BaseButton variant="outline" size="lg" full-width>
              Khám phá sách
            </BaseButton>
          </router-link>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import AppHeader from '@/components/layout/AppHeader.vue';
import BaseButton from '@/components/common/BaseButton.vue';
</script>