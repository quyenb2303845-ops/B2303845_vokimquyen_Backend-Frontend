<template>
  <div class="fixed inset-0 bg-gray-600 bg-opacity-50 overflow-y-auto h-full w-full z-50">
    <div class="relative top-20 mx-auto p-5 border w-96 shadow-lg rounded-md bg-white">
      <div class="mt-3">
        <h3 class="text-lg font-medium text-gray-900 mb-4">
          Phê duyệt yêu cầu mượn sách
        </h3>
        
        <div class="mb-4 p-3 bg-gray-50 rounded-lg">
          <p class="text-sm font-medium text-gray-900">{{ borrowing?.book.title }}</p>
          <p class="text-sm text-gray-500">{{ borrowing?.user.firstName }} {{ borrowing?.user.lastName }}</p>
        </div>
        
        <form @submit.prevent="handleSubmit" class="space-y-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Thời gian mượn (ngày)
            </label>
            <select v-model="form.borrowingPeriodDays" class="input">
              <option value="7">7 ngày</option>
              <option value="14">14 ngày</option>
              <option value="21">21 ngày</option>
              <option value="30">30 ngày</option>
            </select>
          </div>
          
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">
              Ghi chú (tùy chọn)
            </label>
            <textarea
              v-model="form.adminNotes"
              rows="3"
              class="input"
              placeholder="Nhập ghi chú cho người dùng..."
            ></textarea>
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
              variant="primary"
              :loading="isLoading"
            >
              Phê duyệt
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
  approve: [data: { borrowingPeriodDays: number; adminNotes?: string }];
  cancel: [];
}>();

const form = ref({
  borrowingPeriodDays: 14,
  adminNotes: ''
});

const isLoading = ref(false);

const handleSubmit = async () => {
  isLoading.value = true;
  
  try {
    emit('approve', {
      borrowingPeriodDays: form.value.borrowingPeriodDays,
      adminNotes: form.value.adminNotes || undefined
    });
  } finally {
    isLoading.value = false;
  }
};
</script>