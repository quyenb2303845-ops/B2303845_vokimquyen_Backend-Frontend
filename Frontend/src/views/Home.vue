<template>
  <div>
    <AppHeader />
    
    <!-- Hero Section -->
    <section class="bg-gradient-to-r from-primary-600 to-primary-800 text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24">
        <div class="text-center">
          <h1 class="text-4xl md:text-6xl font-bold mb-6">
            Hệ thống Mượn Sách Trực Tuyến
          </h1>
          <p class="text-xl md:text-2xl mb-8 text-primary-100">
            Khám phá thế giới tri thức với hàng ngàn đầu sách phong phú
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <router-link to="/books">
              <BaseButton variant="secondary" size="lg">
                Khám phá sách
              </BaseButton>
            </router-link>
            <router-link v-if="!authStore.isAuthenticated" to="/register">
              <BaseButton variant="outline" size="lg" class="text-white border-white hover:bg-white hover:text-primary-600">
                Đăng ký ngay
              </BaseButton>
            </router-link>
          </div>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section class="py-16 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-12">
          <h2 class="text-3xl font-bold text-gray-900 mb-4">
            Tại sao chọn chúng tôi?
          </h2>
          <p class="text-lg text-gray-600">
            Trải nghiệm mượn sách hiện đại, tiện lợi và hiệu quả
          </p>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="text-center">
            <div class="w-16 h-16 bg-primary-100 rounded-full flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-primary-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.746 0 3.332.477 4.5 1.253v13C19.832 18.477 18.246 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
              </svg>
            </div>
            <h3 class="text-xl font-semibold text-gray-900 mb-2">Thư viện phong phú</h3>
            <p class="text-gray-600">Hàng ngàn đầu sách từ nhiều thể loại khác nhau</p>
          </div>
          
          <div class="text-center">
            <div class="w-16 h-16 bg-primary-100 rounded-full flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-primary-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
              </svg>
            </div>
            <h3 class="text-xl font-semibold text-gray-900 mb-2">Mượn sách nhanh chóng</h3>
            <p class="text-gray-600">Quy trình mượn sách đơn giản, nhanh chóng</p>
          </div>
          
          <div class="text-center">
            <div class="w-16 h-16 bg-primary-100 rounded-full flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-primary-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <h3 class="text-xl font-semibold text-gray-900 mb-2">Quản lý hiệu quả</h3>
            <p class="text-gray-600">Theo dõi lịch sử mượn và thời hạn trả sách</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Popular Books Section -->
    <section class="py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center mb-8">
          <h2 class="text-3xl font-bold text-gray-900">Sách phổ biến</h2>
          <router-link to="/books" class="text-primary-600 hover:text-primary-700 font-medium">
            Xem tất cả →
          </router-link>
        </div>
        
        <div v-if="booksStore.isLoading" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <div v-for="i in 4" :key="i" class="animate-pulse">
            <div class="bg-gray-300 h-64 rounded-lg mb-4"></div>
            <div class="h-4 bg-gray-300 rounded mb-2"></div>
            <div class="h-4 bg-gray-300 rounded w-3/4"></div>
          </div>
        </div>
        
        <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <BookCard
            v-for="book in popularBooks"
            :key="book._id"
            :book="book"
          />
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="bg-primary-600 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h2 class="text-3xl font-bold mb-4">
          Bắt đầu hành trình đọc sách của bạn
        </h2>
        <p class="text-xl mb-8 text-primary-100">
          Đăng ký ngay để trải nghiệm dịch vụ mượn sách trực tuyến tuyệt vời
        </p>
        <router-link v-if="!authStore.isAuthenticated" to="/register">
          <BaseButton variant="secondary" size="lg">
            Đăng ký miễn phí
          </BaseButton>
        </router-link>
        <router-link v-else to="/books">
          <BaseButton variant="secondary" size="lg">
            Khám phá thư viện
          </BaseButton>
        </router-link>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { useAuthStore } from '@/stores/auth';
import { useBooksStore } from '@/stores/books';
import AppHeader from '@/components/layout/AppHeader.vue';
import BaseButton from '@/components/common/BaseButton.vue';
import BookCard from '@/components/books/BookCard.vue';

const authStore = useAuthStore();
const booksStore = useBooksStore();

const popularBooks = ref([]);

onMounted(async () => {
  try {
    // Fetch popular books (first 4 books)
    await booksStore.fetchBooks({ limit: 4, sortBy: 'createdAt', sortOrder: 'desc' });
    popularBooks.value = booksStore.books;
  } catch (error) {
    console.error('Error fetching popular books:', error);
  }
});
</script>