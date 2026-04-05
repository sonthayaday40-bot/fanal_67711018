<template>
  <div class="container">
    <h2>ระบบเบิกอุปกรณ์</h2>

    <p v-if="loading" class="status">http://localhost:5678/webhook/data</p>
    <p v-else-if="errorMessage" class="status error">{{ errorMessage }}</p>

    <table v-else>
      <thead>
        <tr>
          <th>ชื่อ-นามสกุล</th>
          <th>อุปกรณ์</th>
          <th>จำนวน</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(item, index) in equipments" :key="index">
          <td>{{ item.name }}</td>
          <td>{{ item.device }}</td>
          <td>{{ item.quantity }}</td>
        </tr>
        <tr v-if="!equipments.length">
          <td colspan="3">ไม่มีข้อมูล</td>
        </tr>
      </tbody>
    </table>

    <button :disabled="saving" @click="saveData">
      {{ saving ? "กำลังบันทึก..." : "บันทึก" }}
    </button>
  </div>
</template>

<script setup>
import { onMounted, ref } from "vue";

const FETCH_WEBHOOK_URL = "http://localhost:5678/webhook/equipments";
const SAVE_WEBHOOK_URL = "http://localhost:5678/webhook/equipments/save";

const equipments = ref([]);
const loading = ref(false);
const saving = ref(false);
const errorMessage = ref("");

const normalizeEquipments = (payload) => {
  if (Array.isArray(payload)) {
    return payload;
  }

  if (Array.isArray(payload?.data)) {
    return payload.data;
  }

  return [];
};

const fetchData = async () => {
  loading.value = true;
  errorMessage.value = "";

  try {
    const res = await fetch(FETCH_WEBHOOK_URL);

    if (!res.ok) {
      throw new Error(`HTTP ${res.status}`);
    }

    const data = await res.json();
    equipments.value = normalizeEquipments(data);
  } catch (error) {
    console.error("โหลดข้อมูลไม่สำเร็จ", error);
    errorMessage.value = "โหลดข้อมูลจาก Webhook ไม่สำเร็จ";
  } finally {
    loading.value = false;
  }
};

const saveData = async () => {
  saving.value = true;

  try {
    const res = await fetch(SAVE_WEBHOOK_URL, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(equipments.value),
    });

    if (!res.ok) {
      throw new Error(`HTTP ${res.status}`);
    }

    alert("บันทึกสำเร็จ");
  } catch (error) {
    console.error("บันทึกไม่สำเร็จ", error);
    alert("บันทึกไม่สำเร็จ");
  } finally {
    saving.value = false;
  }
};

onMounted(fetchData);
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: auto;
  font-family: Arial, sans-serif;
}

.status {
  margin: 16px 0;
}

.error {
  color: #dc3545;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin: 20px 0;
}

th,
td {
  border: 1px solid #ccc;
  padding: 10px;
  text-align: center;
}

button {
  padding: 10px 20px;
  background: #42b983;
  color: white;
  border: none;
  cursor: pointer;
}

button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}
</style>
