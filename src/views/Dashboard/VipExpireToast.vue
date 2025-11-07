<template>
  <teleport to="body">
    <Transition name="vip-toast">
      <div
        v-if="visible"
        class="fixed top-3 left-1/2 -translate-x-1/2 z-[9999] max-w-2xl w-full px-4"
        role="alert"
      >
        <div
          class="relative bg-indigo-50 border rounded-xl shadow-xl px-4 py-3 text-gray-800"
        >
          <!-- Nút đóng -->
          <button
            @click="handleClose"
            class="absolute top-2 right-3 text-gray-500 hover:text-gray-800 text-sm font-medium"
          >
            ✖
          </button>

          <!-- Tiêu đề -->
          <div class="mb-2">
            <h3 class="font-semibold text-base">
              {{ $t('Thông báo gói VIP') }}
            </h3>
            <p class="text-xs text-gray-600">
              {{ $t('Một số tổ chức của bạn sắp hoặc đã hết hạn gói') }}
            </p>
          </div>

          <!-- Danh sách đã hết hạn -->
          <div
            v-if="expired.length"
            class="mb-2"
          >
            <p class="text-red-600 font-medium text-sm mb-1">
              {{ $t('Đã hết hạn:') }}
            </p>
            <ul class="list-disc list-inside text-sm">
              <li
                v-for="o in expiredLimited"
                :key="o.id"
              >
                {{ o.name }} — {{ $t('hết hạn') }} {{ o.endDate }}
              </li>
            </ul>
            <p
              v-if="expired.length > MAX_DISPLAY"
              class="text-xs text-gray-500 italic mt-1 ml-4"
            >
              {{ $t('...và còn') }} {{ expired.length - MAX_DISPLAY }}
              {{ $t('tổ chức khác') }}
            </p>
          </div>

          <!-- Danh sách sắp hết hạn -->
          <div
            v-if="expiring.length"
            class="mb-2"
          >
            <p class="text-amber-600 font-medium text-sm mb-1">
              {{ $t('Sắp hết hạn:') }}
            </p>
            <ul class="list-disc list-inside text-sm">
              <li
                v-for="o in expiringLimited"
                :key="o.id"
              >
                {{ o.name }} — {{ $t('còn') }} {{ o.daysLeft }}
                {{ $t('ngày') }} ({{ $t('hết hạn') }} {{ o.endDate }})
              </li>
            </ul>
            <p
              v-if="expiring.length > MAX_DISPLAY"
              class="text-xs text-gray-500 italic mt-1 ml-4"
            >
              {{ $t('...và còn') }} {{ expiring.length - MAX_DISPLAY }}
              {{ $t('tổ chức khác') }}
            </p>
          </div>

          <!-- Nút hành động -->
          <div class="mt-3 flex justify-end gap-2">
            <button
              @click="handleClose"
              class="px-3 py-1.5 rounded-md bg-gray-200 hover:bg-gray-300 text-sm font-medium"
            >
              {{ $t('Bỏ qua') }}
            </button>
            <button
              @click="goToBilling"
              class="px-3 py-1.5 rounded-md bg-blue-600 hover:bg-blue-700 text-white text-sm font-medium"
            >
              {{ $t('Gia hạn ngay') }}
            </button>
          </div>
        </div>
      </div>
    </Transition>
  </teleport>
</template>

<script setup>
import { ref, watch, computed } from 'vue'
import dayjs from 'dayjs'
import { useRouter } from 'vue-router'
import { useI18n } from 'vue-i18n'
import { useOrgStore } from '@/stores'

const { t: $t } = useI18n()
const orgStore = useOrgStore()
const router = useRouter()

const visible = ref(false)
const expired = ref([])
const expiring = ref([])

const THRESHOLD_DAYS = 30
const SHOW_ONCE_PER_DAY = true
const MAX_DISPLAY = 2 // 👈 hiển thị tối đa 2 tổ chức

// 🧮 Giới hạn danh sách hiển thị
const expiredLimited = computed(() => expired.value.slice(0, MAX_DISPLAY))
const expiringLimited = computed(() => expiring.value.slice(0, MAX_DISPLAY))

/** 🧮 Tính toán danh sách hết hạn & sắp hết hạn */
// const computeLists = orgs => {
//   const now = dayjs()
//   const soon = now.add(THRESHOLD_DAYS, 'day')
//   const expiredList = []
//   const expiringList = []

//   for (const org of orgs || []) {
//     const end = dayjs(Number(org.org_package?.org_end_date))
//     const start = dayjs(Number(org.org_package?.org_start_date))
//     if (!end.isValid()) continue
//     console.log(start.format('DD/MM/YYYY HH:mm'))
//     console.log(end.format('DD/MM/YYYY HH:mm'))
//     if (end.isBefore(now)) {
//       expiredList.push({
//         id: org._id,
//         name: org.org_info?.org_name || 'Không tên',
//         endDate: end.format('DD/MM/YYYY'),
//       })
//     } else if (end.isBefore(soon)) {
//       expiringList.push({
//         id: org._id,
//         name: org.org_info?.org_name || 'Không tên',
//         daysLeft: end.diff(now, 'day'),
//         endDate: end.format('DD/MM/YYYY'),
//       })
//     }
//   }

//   return { expiredList, expiringList }
// }

/** 🧮 Tính toán danh sách hết hạn & sắp hết hạn (có xử lý gói FREE mới hết hạn) */
const computeLists = orgs => {
  const now = dayjs()
  const soon = now.add(THRESHOLD_DAYS, 'day')
  const expiredList = []
  const expiringList = []

  for (const org of orgs || []) {
    const pkg = org.org_package || {}
    const end = dayjs(Number(pkg.org_end_date))
    const start = dayjs(Number(pkg.org_start_date))
    const type = pkg.org_package_type

    if (type === 'FREE') {
      // 🧩 Nếu gói là FREE và mới được set trong vòng 3 ngày gần đây → coi là "vừa hết hạn"
      const daysSinceStart = now.diff(start, 'day')
      if (daysSinceStart <= 30) {
        expiredList.push({
          id: org._id,
          name: org.org_info?.org_name || 'Không tên',
          endDate: start.format('DD/MM/YYYY'), // ngày bị reset
          note: '(mới hết hạn)',
        })
      }
      continue // bỏ qua check khác
    }

    if (!end.isValid()) continue

    // 🧠 Check bình thường cho gói trả phí
    if (end.isBefore(now)) {
      expiredList.push({
        id: org._id,
        name: org.org_info?.org_name || 'Không tên',
        endDate: end.format('DD/MM/YYYY'),
      })
    } else if (end.isBefore(soon)) {
      expiringList.push({
        id: org._id,
        name: org.org_info?.org_name || 'Không tên',
        daysLeft: end.diff(now, 'day'),
        endDate: end.format('DD/MM/YYYY'),
      })
    }
  }

  return { expiredList, expiringList }
}

/** 🪄 Kiểm tra & hiển thị toast */
function maybeShow() {
  const today = dayjs().format('YYYY-MM-DD')
  const last = localStorage.getItem('vip_toast_shown_at')

  if (!expired.value.length && !expiring.value.length) return
  if (SHOW_ONCE_PER_DAY && last === today) return

  visible.value = true
}

/** 🕵️ Theo dõi orgStore */
watch(
  () => orgStore.list_org,
  list => {
    if (!Array.isArray(list) || !list.length) return
    const { expiredList, expiringList } = computeLists(list)
    expired.value = expiredList
    expiring.value = expiringList
    maybeShow()
  },
  { immediate: true, deep: true }
)

/** ❌ Đóng toast */
function handleClose() {
  visible.value = false
  if (SHOW_ONCE_PER_DAY) {
    const today = dayjs().format('YYYY-MM-DD')
    localStorage.setItem('vip_toast_shown_at', today)
  }
}

/** 💳 Điều hướng đến trang gia hạn */
function goToBilling() {
  const target = expired.value[0] ?? expiring.value[0]
  if (target) {
    router.push({ name: 'OrgBilling', params: { orgId: target.id } })
  } else {
    router.push({ name: 'Billing' })
  }
  handleClose()
}
</script>

<style scoped>
.vip-toast-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}
.vip-toast-enter-active {
  transition: all 0.25s ease;
}
.vip-toast-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
.vip-toast-leave-active {
  transition: all 0.25s ease;
}
</style>
