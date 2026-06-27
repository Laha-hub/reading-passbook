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
  <div class="container">
    <h1>読書通帳</h1>

    <div class="stats-card">
      <div class="stats-number">{{ filteredBooks.length }}</div>
      <div class="stats-label">読書冊数</div>
    </div>

    <div class="toolbar">
      <input class="search-input" v-model="searchText" placeholder="タイトル検索" />
      <label for="" class="file-upload">
        📁 CSVを読み込む
        <input type="file" accept=".csv" @change="handleFileChange" />
      </label>
    </div>
    <table class="book-table">
      <thead>
        <tr>
          <th>タイトル</th>
          <th>著者</th>
          <th>貸出日</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="book in filteredBooks" :key="book.title">
          <td class="book-title">{{ book.title }}</td>
          <td>{{ book.author }}</td>
          <td class="book-date">{{ book.borrowedAt }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
