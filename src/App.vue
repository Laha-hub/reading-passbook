<script setup>
import { ref, computed } from 'vue';
import Papa from 'papaparse';

const books = ref([]);
const searchText = ref('');

const filteredBooks = computed(() => {
  return books.value.filter((book) =>
    book.title.includes(searchText.value)
  );
});

const handleFileChange = (event) => {
  const file = event.target.files[0];

  if (!file) return;

  Papa.parse(file, {
    header: false,
    complete: (results) => {
      const rows = results.data.slice(1); // ヘッダー除外

      books.value = rows
        .filter(row => row.length >= 5 && row[1] !== 'タイトル')
        .map(row => ({
          id: row[0],
          title: row[1],
          author: row[2],
          borrowedAt: row[3],
        }))
    }
  });
}
</script>

<template>
  <h1>読書通帳</h1>

  <input v-model="searchText" placeholder="タイトル検索">

  <div>
    <input type="file" accept=".csv" @change="handleFileChange" />
  </div>

  <table>
    <thead>
      <tr>
        <th>タイトル</th>
        <th>著者</th>
        <th>貸出日</th>
      </tr>
    </thead>

    <tbody>
      <tr v-for="book in filteredBooks" :key="book.title">
        <td>{{ book.title }}</td>
        <td>{{ book.author }}</td>
        <td>{{ book.borrowedAt }}</td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped>
table {
  width: 100%;
  border-collapse: collapse;
  font-family: monospace;
}

th {
  text-align: left;
  border-bottom: 2px solid #333;
  padding: 8px;
  font-size: 12px;
  color: #666;
}

td {
  padding: 8px;
  border-bottom: 1px solid #eee;
  font-size: 13px;
}

tr:hover {
  background: #f7f7f7;
}

h1 {
  font-size: 18px;
  margin-bottom: 12px;
}

/* 通帳っぽい余白 */
table {
  background: white;
}
</style>
