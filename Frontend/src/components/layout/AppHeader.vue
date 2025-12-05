<template>
  <header class="bg-white shadow-sm border-b border-gray-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between items-center h-16">
        <!-- Logo and Navigation -->
        <div class="flex items-center">
          <router-link to="/" class="flex items-center">
            <div class="flex-shrink-0">
              <h1 class="text-xl font-bold text-primary-600">📚 BookLibrary</h1>
            </div>
          </router-link>
          
          <nav class="hidden md:ml-8 md:flex md:space-x-8">
            <router-link
              to="/"
              class="text-gray-500 hover:text-gray-900 px-3 py-2 rounded-md text-sm font-medium"
              :class="{ 'text-primary-600': $route.name === 'Home' }"
            >
              Trang chủ
            </router-link>
            
            <router-link
              to="/books"
              class="text-gray-500 hover:text-gray-900 px-3 py-2 rounded-md text-sm font-medium"
              :class="{ 'text-primary-600': $route.name === 'BookCatalog' }"
            >
              Danh mục sách
            </router-link>
            
            <router-link
              v-if="authStore.isAuthenticated"
              to="/dashboard"
              class="text-gray-500 hover:text-gray-900 px-3 py-2 rounded-md text-sm font-medium"
              :class="{ 'text-primary-600': $route.name === 'UserDashboard' }"
            >
              Dashboard
            </router-link>
            
            <router-link
              v-if="authStore.isAdmin"
              to="/admin"
              class="text-gray-500 hover:text-gray-900 px-3 py-2 rounded-md text-sm font-medium"
              :class="{ 'text-primary-600': $route.name?.toString().startsWith('Admin') }"
            >
              Quản trị
            </router-link>
          </nav>
        </div>
        
        <!-- User Menu -->
        <div class="flex items-center space-x-4">
          <div v-if="!authStore.isAuthenticated" class="flex items-center space-x-2">
            <router-link to="/login">
              <BaseButton variant="outline" size="sm">
                Đăng nhập
              </BaseButton>
            </router-link>
            
            <router-link to="/register">
              <BaseButton variant="primary" size="sm">
                Đăng ký
              </BaseButton>
            </router-link>
          </div>
          
          <div v-else class="relative">
            <button
              @click="showUserMenu = !showUserMenu"
              class="flex items-center text-sm rounded-full focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-primary-500"
            >
              <div class="flex items-center space-x-2">
                <div class="w-8 h-8 bg-primary-600 rounded-full flex items-center justify-center">
                  <span class="text-white text-sm font-medium">
                    {{ userInitials }}
                  </span>
                </div>
                <span class="hidden md:block text-gray-700">{{ authStore.user?.fullName || authStore.user?.firstName }}</span>
                <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                </svg>
              </div>
            </button>
            
            <!-- User Dropdown Menu -->
            <div
              v-if="showUserMenu"
              class="absolute right-0 mt-2 w-48 bg-white rounded-md shadow-lg py-1 z-50 border border-gray-200"
              @click="showUserMenu = false"
            >
              <router-link
                to="/profile"
                class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100"
              >
                Hồ sơ cá nhân
              </router-link>
              
              <router-link
                to="/borrowing-history"
                class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100"
              >
                Lịch sử mượn sách
              </router-link>
              
              <div class="border-t border-gray-100"></div>
              
              <button
                @click="handleLogout"
                class="block w-full text-left px-4 py-2 text-sm text-gray-700 hover:bg-gray-100"
              >
                Đăng xuất
              </button>
            </div>
          </div>
          
          <!-- Mobile menu button -->
          <button
            @click="showMobileMenu = !showMobileMenu"
            class="md:hidden inline-flex items-center justify-center p-2 rounded-md text-gray-400 hover:text-gray-500 hover:bg-gray-100 focus:outline-none focus:ring-2 focus:ring-inset focus:ring-primary-500"
          >
            <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path v-if="!showMobileMenu" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
              <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>
      </div>
      
      <!-- Mobile menu -->
      <div v-if="showMobileMenu" class="md:hidden">
        <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3 border-t border-gray-200">
          <router-link
            to="/"
            class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-gray-900 hover:bg-gray-50"
            @click="showMobileMenu = false"
          >
            Trang chủ
          </router-link>
          
          <router-link
            to="/books"
            class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-gray-900 hover:bg-gray-50"
            @click="showMobileMenu = false"
          >
            Danh mục sách
          </router-link>
          
          <router-link
            v-if="authStore.isAuthenticated"
            to="/dashboard"
            class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-gray-900 hover:bg-gray-50"
            @click="showMobileMenu = false"
          >
            Dashboard
          </router-link>
          
          <router-link
            v-if="authStore.isAdmin"
            to="/admin"
            class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-gray-900 hover:bg-gray-50"
            @click="showMobileMenu = false"
          >
            Quản trị
          </router-link>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { useRouter } from 'vue-router';
import { useAuthStore } from '@/stores/auth';
import BaseButton from '@/components/common/BaseButton.vue';

const router = useRouter();
const authStore = useAuthStore();

const showUserMenu = ref(false);
const showMobileMenu = ref(false);

const userInitials = computed(() => {
  if (!authStore.user) return '';
  const firstName = authStore.user.firstName || '';
  const lastName = authStore.user.lastName || '';
  return (firstName.charAt(0) + lastName.charAt(0)).toUpperCase();
});

const handleLogout = async () => {
  try {
    await authStore.logout();
    router.push('/');
  } catch (error) {
    console.error('Logout error:', error);
  }
};

// Close menus when clicking outside
const handleClickOutside = (event: Event) => {
  const target = event.target as Element;
  if (!target.closest('.relative')) {
    showUserMenu.value = false;
  }
  if (!target.closest('.md\\:hidden')) {
    showMobileMenu.value = false;
  }
};

onMounted(() => {
  document.addEventListener('click', handleClickOutside);
});

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside);
});
</script>