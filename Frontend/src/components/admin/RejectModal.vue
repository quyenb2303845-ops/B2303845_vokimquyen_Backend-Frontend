<template>
  <div class="fixed inset-0 bg-gray-600 bg-opacity-50 overflow-y-auto h-full w-full z-50">
    <div class="relative top-20 mx-auto p-5 border w-96 shadow-lg rounded-md bg-white">
      <div class="mt-3">
        <h3 class="text-lg font-medium text-gray-900 mb-4">
          Từ chối yêu cầu mượn sách
        </h3>
        
        <div class="mb-4 p-3 bg-gray-50 rounded-lg">
          <p class="text-sm font-medium text-gray-900">{{ borrowing?.book.title }}</p>
          <p class="text-sm text-gray-500">{{ borrowing?.user.firstName }} {{ borrowing?.user.lastName }}</p>
        </div>
        
        <form @submit.prevent="handleSubmit" class="space-y-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Lý do từ chối <span class="text-red-500">*</span>
            </label>
            <textarea
              v-model="adminNotes"
              rows="4"
              class="input"
              placeholder="Nhập lý do từ chối yêu cầu..."
              required
              :class="{ 'border-red-300': error }"
            ></textarea>
            <p v-if="error" class="mt-1 text-sm text-red-600">{{ error }}</p>
          </div>
          
          <div class="flex justify-end space-x-3 pt-4">
            <BaseButton
              type="button"
              @click="$emit('cancel')"
              variant="outline"
            >
              Hủy
            </BaseButton>
            
            <BaseButton
              type="submit"
              variant="danger"
              :loading="isLoading"
              :disabled="!adminNotes.trim()"
            >
              Từ chối
            </BaseButton>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import type { BorrowingRequest } from '@/types';
import BaseButton from '@/components/common/BaseButton.vue';

interface Props {
  borrowing: BorrowingRequest | null;
}

defineProps<Props>();

const emit = defineEmits<{
  reject: [adminNotes: string];
  cancel: [];
}>();

const adminNotes = ref('');
const error = ref('');
const isLoading = ref(false);

const handleSubmit = async () => {
  error.value = '';
  
  if (!adminNotes.value.trim()) {
    error.value = 'Vui lòng nhập lý do từ chối';
    return;
  }
  
  if (adminNotes.value.trim().length < 10) {
    error.value = 'Lý do từ chối phải có ít nhất 10 ký tự';
    return;
  }
  
  isLoading.value = true;
  
  try {
    emit('reject', adminNotes.value.trim());
  } finally {
    isLoading.value = false;
  }
};
</script>