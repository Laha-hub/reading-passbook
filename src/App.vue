<script setup>
import { ref, computed } from 'vue';
import Papa from 'papaparse';

const searchText = ref('');

const books = [
  {
    title: '食欲人',
    author: 'デイヴィッド・ローベンハイマー',
    borrowedAt: '2026-06-06'
  },
  {
    title: '嫌われる勇気',
    author: '岸見一郎',
    borrowedAt: '2026-06-10'
  }
];

const filteredBooks = computed(() => {
  return books.filter((book) =>
    book.title.includes(searchText.value)
  );
});

const handleFileChange = (event) => {
  const file = event.target.files[0];

  if (!file) {
    return;
  }

  console.log(file);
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
