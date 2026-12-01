<template>
  <q-page padding>
    <div class="text-h4 q-mb-md">
      Version Control + Docker Demo (Quasar)
    </div>

    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Git Workflow (ตัวอย่างขั้นตอนทำงาน)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(step, index) in gitSteps" :key="index">
            <q-item-section avatar>
              <q-badge>{{ index + 1 }}</q-badge>
            </q-item-section>
            <q-item-section>
              <q-item-label>{{ step.title }}</q-item-label>
              <q-item-label caption>{{ step.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <!-- เพิ่ม class q-mb-md เพื่อเว้นระยะห่างจากการ์ดถัดไป -->
    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Docker Concepts (สรุปสั้น ๆ)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(item, index) in dockerItems" :key="index">
            <q-item-section>
              <q-item-label>{{ item.title }}</q-item-label>
              <q-item-label caption>{{ item.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Docker Quick Reference</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(item, index) in dockerQuickRef" :key="index">
            <q-item-section avatar>
              <q-badge color="primary">{{ index + 1 }}</q-badge>
            </q-item-section>
            <q-item-section>
              <q-item-label>
                <code>{{ item.command }}</code>
              </q-item-label>
              <q-item-label caption class="q-mt-xs">
                ใช้เมื่อไร: {{ item.whenToUse }}
              </q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <!-- การ์ดแสดงข้อมูลที่ดึงมาจาก Express API (/api/demo) -->
    <q-card>
      <q-card-section>
        <div class="text-h6">ข้อมูลจาก Express API</div>

        <!-- แสดงตัวหมุนโหลดขณะกำลังเรียก API -->
        <q-spinner v-if="loading" color="primary" size="2em" aria-label="กำลังโหลด" />

        <!-- แสดงข้อความแจ้งเตือนเมื่อเรียก API ไม่สำเร็จ -->
        <q-banner v-else-if="apiError" class="bg-red-1 text-red-9" role="alert">
          {{ apiError }}
        </q-banner>

        <!-- แสดงรายการข้อมูลเมื่อโหลดสำเร็จ -->
        <q-list v-else-if="apiData" bordered separator class="q-mt-sm">
          <q-item v-for="(item, key) in apiData" :key="key">
            <q-item-section>
              <q-item-label>{{ item.title }}</q-item-label>
              <q-item-label caption>{{ item.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>

        <!-- ปุ่มกดเรียกข้อมูลใหม่และปิดการใช้งานชั่วคราวระหว่างกำลังโหลด -->
        <q-btn
          class="q-mt-md"
          color="primary"
          label="โหลดข้อมูลใหม่"
          :disable="loading"
          @click="fetchData"
        />
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
// นำเข้า hook ของ Vue และ axios สำหรับเรียก API
import { onMounted, ref } from 'vue'
import axios from 'axios'

const gitSteps = [
  {
    title: 'แก้โค้ด Quasar ใน src/',
    detail: 'เพิ่มหน้า / component ใหม่ เช่น IndexPage.vue, Layout ต่าง ๆ',
  },
  {
    title: 'ตรวจสอบสถานะไฟล์',
    detail: 'ใช้คำสั่ง `git status` ดูว่าไฟล์ไหนเปลี่ยนแปลงบ้าง',
  },
  {
    title: 'เพิ่มไฟล์เข้า staging',
    detail: 'จากรากโปรเจกต์ ใช้ git add frontend/src/pages/IndexPage.vue',
  },
  {
    title: 'สร้าง commit พร้อมข้อความแบบ Conventional Commits',
    detail: 'เช่น `feat: add Git workflow demo page`',
  },
  {
    title: 'push ขึ้น GitHub',
    detail: 'ใช้ git push -u origin feature/quasar-demo แล้วเปิด Pull Request',
  },
]

const dockerItems = [
  {
    title: 'Image',
    detail: 'แพ็กเกจที่มีไฟล์และการตั้งค่าที่ใช้สร้าง container เช่น image ที่รวม Quasar SPA กับ Nginx',
  },
  {
    title: 'Container',
    detail: 'อินสแตนซ์ที่สร้างจาก image เช่น container ที่รัน Nginx เพื่อเสิร์ฟไฟล์ Quasar',
  },
  {
    title: 'Volume',
    detail: 'เก็บข้อมูลให้คงอยู่แยกจากวงจรชีวิตของ container เช่น ไฟล์อัปโหลดของ backend',
  },
  {
    title: 'Network',
    detail: 'ให้บริการใน Docker ติดต่อกันได้ เช่น Nginx ส่งต่อคำขอไปยัง Express',
  },
]

const dockerQuickRef = [
  {
    command: 'docker build -t my-quasar-frontend:latest -f frontend/Dockerfile ./frontend',
    whenToUse: 'ใช้เมื่อต้องการสร้าง Docker image ใหม่จาก Dockerfile และซอร์สโค้ดในโฟลเดอร์ frontend',
  },
  {
    command: 'docker run -d -p 8080:80 --name my-quasar-frontend-container my-quasar-frontend:latest',
    whenToUse: 'ใช้เมื่อต้องการรัน container แบบเบื้องหลังและแมปพอร์ต 8080 ของเครื่องไปยังพอร์ต 80 ใน container',
  },
  {
    command: 'docker compose up -d --build',
    whenToUse: 'ใช้เมื่อต้องการ build image และสั่งรันทุกบริการที่กำหนดใน docker-compose.yml แบบเบื้องหลัง',
  },
  {
    command: 'docker compose down',
    whenToUse: 'ใช้เมื่อต้องการหยุดและลบ container รวมถึงเครือข่ายที่สร้างจาก Docker Compose เมื่อเลิกใช้งาน',
  },
]

// เก็บข้อมูล API, สถานะกำลังโหลด และข้อความผิดพลาด
const apiData = ref(null)
const loading = ref(false)
const apiError = ref('')

// ดึงข้อมูลจาก /api/demo ผ่าน proxy ของ dev server หรือ Nginx
async function fetchData() {
  loading.value = true
  apiError.value = ''
  try {
    const { data } = await axios.get('/api/demo', { timeout: 5000 })
    apiData.value = data
  } catch {
    apiError.value = 'โหลดข้อมูลจาก Express API ไม่สำเร็จ ลองกดโหลดข้อมูลใหม่'
  } finally {
    loading.value = false
  }
}

// เรียกข้อมูลอัตโนมัติเมื่อเปิดหน้า
onMounted(fetchData)
</script>
```[cite: 1]

### ทดสอบหน้าเว็บ

1. รัน Express ที่พอร์ต 3000 ค้างไว้ (`npm start` ใน `backend`) แล้วรัน Quasar dev server จากรากโปรเจกต์:
   ```bash
   npm --prefix frontend run dev
