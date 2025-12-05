<template>
  <div class="p-6 hover:bg-gray-50">
    <div class="flex items-start space-x-4">
      <!-- Book Cover -->
      <div class="flex-shrink-0">
        <img
          :src="borrowing.book.coverImageUrl || '/placeholder-book.jpg'"
          :alt="borrowing.book.title"
          class="w-16 h-20 object-cover rounded"
          @error="handleImageError"
        />
      </div>
      
      <!-- Request Info -->
      <div class="flex-1 min-w-0">
        <div class="flex items-start justify-between">
          <div class="flex-1">
            <!-- Book Info -->
            <h3 class="text-sm font-medium text-gray-900 truncate">
              {{ borrowing.book.title }}
            </h3>
            <p class="text-sm text-gray-500">{{ borrowing.book.author }}</p>
            
            <!-- User Info -->
            <div class="mt-2 flex items-center space-x-2">
              <div class="w-6 h-6 bg-primary-100 rounded-full flex items-center justify-center">
                <span class="text-primary-600 font-medium text-xs">
                  {{ getUserInitials(borrowing.user) }}
                </span>
              </div>
              <div>
                <p class="text-sm font-medium text-gray-900">
                  {{ borrowing.user.firstName }} {{ borrowing.user.lastName }}
                </p>
                <p class="text-xs text-gray-500">{{ borrowing.user.email }}</p>
              </div>
            </div>
            
            <!-- Status Badge -->
            <div class="mt-3">
              <span
                :class="[
                  'inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium',
                  getStatusColor(borrowing.status)
                ]"
              >
                {{ getStatusText(borrowing.status) }}
              </span>
            </div>
            
            <!-- Dates -->
            <div class="mt-3 text-xs text-gray-500 space-y-1">
              <div>
                Ngày yêu cầu: {{ formatDate(borrowing.requestDate) }}
              </div>
              <div v-if="borrowing.approvalDate">
                Ngày duyệt: {{ formatDate(borrowing.approvalDate) }}
              </div>
              <div v-if="borrowing.dueDate" class="flex items-center">
                <span>Hạn trả: {{ formatDate(borrowing.dueDate) }}</span>
                <span
                  v-if="isOverdue(borrowing.dueDate) && borrowing.status === 'approved'"
                  class="ml-2 text-red-600 font-medium"
                >
                  (Quá hạn {{ Math.abs(getDaysUntilDue(borrowing.dueDate)) }} ngày)
                </span>
                <span
                  v-else-if="borrowing.status === 'approved'"
                  :class="[
                    'ml-2 font-medium',
                    getDaysUntilDue(borrowing.dueDate) <= 3 ? 'text-orange-600' : 'text-green-600'
                  ]"
                >
                  (Còn {{ getDaysUntilDue(borrowing.dueDate) }} ngày)
                </span>
              </div>
              <div v-if="borrowing.returnDate">
                Ngày trả: {{ formatDate(borrowing.returnDate) }}
              </div>
            </div>
            
            <!-- Overdue Fee -->
            <div v-if="borrowing.overdueFee > 0" class="mt-2">
              <span class="text-sm text-red-600 font-medium">
                Phí quá hạn: {{ formatCurrency(borrowing.overdueFee) }}
                <span v-if="!borrowing.overdueFeePaid" class="text-xs">(Chưa thanh toán)</span>
              </span>
            </div>
            
            <!-- Admin Notes -->
            <div v-if="borrowing.adminNotes" class="mt-2">
              <p class="text-xs text-gray-600">
                <span class="font-medium">Ghi chú:</span> {{ borrowing.adminNotes }}
              </p>
            </div>
          </div>
          
          <!-- Actions -->
          <div v-if="borrowing.status === 'pending'" class="flex-shrink-0 ml-4 space-y-2">
            <div class="flex flex-col space-y-2">
              <BaseButton
                @click="$emit('approve', borrowing)"
                variant="primary"
                size="sm"
              >
                Phê duyệt
              </BaseButton>
              
              <BaseButton
                @click="$emit('reject', borrowing)"
                variant="danger"
                size="sm"
              >
                Từ chối
              </BaseButton>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import type { BorrowingRequest, User } from '@/types';
import BaseButton from '@/components/common/BaseButton.vue';
import { 
  formatDate, 
  formatCurrency, 
  getStatusText, 
  getStatusColor, 
  getDaysUntilDue, 
  isOverdue 
} from '@/utils/formatters';

interface Props {
  borrowing: BorrowingRequest;
}

defineProps<Props>();

const emit = defineEmits<{
  approve: [borrowing: BorrowingRequest];
  reject: [borrowing: BorrowingRequest];
}>();

const getUserInitials = (user: User): string => {
  return (user.firstName.charAt(0) + user.lastName.charAt(0)).toUpperCase();
};

const handleImageError = (event: Event) => {
  const img = event.target as HTMLImageElement;
  img.src = '/placeholder-book.jpg';
};
</script>