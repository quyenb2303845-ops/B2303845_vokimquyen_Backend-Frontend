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
      
      <!-- Book Info -->
      <div class="flex-1 min-w-0">
        <div class="flex items-start justify-between">
          <div class="flex-1">
            <h3 class="text-sm font-medium text-gray-900 truncate">
              {{ borrowing.book.title }}
            </h3>
            <p class="text-sm text-gray-500">{{ borrowing.book.author }}</p>
            
            <!-- Status Badge -->
            <div class="mt-2">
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
            <div class="mt-2 text-xs text-gray-500 space-y-1">
              <div v-if="borrowing.requestDate">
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
          <div v-if="showActions && borrowing.status === 'approved'" class="flex-shrink-0 ml-4">
            <BaseButton
              @click="$emit('return', borrowing._id)"
              variant="outline"
              size="sm"
            >
              Trả sách
            </BaseButton>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import type { BorrowingRequest } from '@/types';
import BaseButton from '@/components/common/BaseButton.vue';
import { formatDate, formatCurrency, getStatusText, getStatusColor, getDaysUntilDue, isOverdue } from '@/utils/formatters';

interface Props {
  borrowing: BorrowingRequest;
  showActions?: boolean;
}

defineProps<Props>();

const emit = defineEmits<{
  return: [borrowingId: string];
}>();

const handleImageError = (event: Event) => {
  const img = event.target as HTMLImageElement;
  img.src = '/placeholder-book.jpg';
};
</script>