<script setup>
import { ref, computed } from 'vue';

// Data diseminasi awal [cite: 396]
const dataDiseminasi = ref([
  { id: 1, judul: 'Data A', kategori: 'Pendidikan', nilai: 100 },
  { id: 2, judul: 'Data B', kategori: 'Kesehatan', nilai: 150 },
  { id: 3, judul: 'Data C', kategori: 'Pendidikan', nilai: 200 }
]);

// --- JAWABAN LATIHAN 2 ---

// TODO 1 & 2: Buat ref untuk search dan kategori [cite: 402]
const searchTerm = ref('');
const selectedKategori = ref(''); // String kosong berarti 'Semua'

// TODO 3: Buat computed untuk data yang sudah difilter [cite: 403]
const dataFiltered = computed(() => {
  let data = dataDiseminasi.value;

  // 1. Filter berdasarkan search term (di judul)
  if (searchTerm.value) {
    data = data.filter(item =>
      item.judul.toLowerCase().includes(searchTerm.value.toLowerCase())
    );
  }

  // 2. Filter berdasarkan kategori
  if (selectedKategori.value) {
    data = data.filter(item => item.kategori === selectedKategori.value);
  }

  return data;
});

// Computed untuk list kategori unik (tambahan, agar dropdown-nya dinamis)
const kategoriList = computed(() => {
  // Ambil semua kategori, lalu buat unik
  const allKategori = dataDiseminasi.value.map(item => item.kategori);
  return [...new Set(allKategori)]; // ['Pendidikan', 'Kesehatan']
});

// TODO 4: Buat method untuk reset filter [cite: 404]
const resetFilter = () => {
  searchTerm.value = '';
  selectedKategori.value = '';
};

</script>

<template>
  <div class="filter-dashboard">
    <h2>Filter Dashboard Diseminasi</h2>

    <div class="form-group">
      <label for="search">Cari Judul: </label>
      <input id="search" v-model="searchTerm" type="text" placeholder="Ketik judul...">
    </div>

    <div class="form-group">
      <label for="kategori">Pilih Kategori: </label>
      <select id="kategori" v-model="selectedKategori">
        <option value="">Semua Kategori</option>
        <option v-for="kategori in kategoriList" :key="kategori" :value="kategori">
          {{ kategori }}
        </option>
      </select>
    </div>

    <button @click="resetFilter">Reset Filter</button>

    <hr>

    <h3>
      Hasil Filter: 
      ({{ dataFiltered.length }} dari {{ dataDiseminasi.length }} total data)
    </h3>

    <ul>
      <li v-for="item in dataFiltered" :key="item.id">
        <strong>{{ item.judul }}</strong> ({{ item.kategori }}) - Nilai: {{ item.nilai }}
      </li>
      <li v-if="dataFiltered.length === 0">
        Data tidak ditemukan.
      </li>
    </ul>
  </div>
</template>

<style scoped>
.filter-dashboard {
  font-family: sans-serif;
  padding: 20px;
  background-color: #f4f4f4;
  border-radius: 8px;
  max-width: 600px;
  margin: 20px auto;
}
.form-group {
  margin-bottom: 15px;
}
.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}
.form-group input,
.form-group select {
  width: 100%;
  padding: 8px;
  box-sizing: border-box; /* Penting agar padding tidak merusak layout */
}
hr {
  margin: 20px 0;
}
ul {
  list-style: none;
  padding: 0;
}
li {
  background: white;
  padding: 10px;
  margin-bottom: 5px;
  border-radius: 4px;
}
</style>