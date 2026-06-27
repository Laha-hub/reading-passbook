<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import Papa from 'papaparse';

const books = ref([]);
const searchText = ref('');
const displayCount = ref(20);

const filteredBooks = computed(() =>
  books.value.filter((book) => book.title.includes(searchText.value))
);

const displayedBooks = computed(() =>
  filteredBooks.value.slice(0, displayCount.value)
);

const onScroll = () => {
  if (window.innerHeight + window.scrollY >= document.body.offsetHeight - 200) {
    if (displayCount.value < filteredBooks.value.length) {
      displayCount.value += 20;
    }
  }
};

onMounted(() => window.addEventListener('scroll', onScroll));
onUnmounted(() => window.removeEventListener('scroll', onScroll));

// YYYY/MM/DD → YYYY年M月D日
const formatDate = (dateStr) => {
  if (!dateStr) return '';
  const match = dateStr.match(/(\d{4})[\/\-](\d{1,2})[\/\-](\d{1,2})/);
  if (!match) return dateStr;
  return `${match[1]}年${parseInt(match[2])}月${parseInt(match[3])}日`;
};

// 連番を4桁ゼロ埋めで生成
const formatNo = (index) => String(index + 1).padStart(4, '0');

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
          borrowedAt: formatDate(row[3]),
        }))
    }
  });
}
</script>

<template>
  <div class="container">
    <header class="header">
      <div class="brand">
        <div class="logo">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="36"
            height="36"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/>
            <path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/>
          </svg>
        </div>
        <div>
          <h1>読書通帳</h1>
          <p class="subtitle">Reading Passbook</p>
        </div>
      </div>

      <p class="tagline">〜 あなたの読書を、かたちに残そう 〜</p>
    </header>

    <div class="toolbar">
      <label class="file-upload">
        <span class="upload-icon">⬆</span>

        <div>
          <strong>CSVファイルを選択</strong>
          <small>貸出履歴CSVをアップロード</small>
        </div>

        <input type="file" accept=".csv" @change="handleFileChange" />
      </label>

      <div class="search-wrapper">
        <svg class="search-icon" xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="11" cy="11" r="8"/>
          <line x1="21" y1="21" x2="16.65" y2="16.65"/>
        </svg>
        <input class="search-input" v-model="searchText" @input="displayCount = 20" placeholder="タイトルで検索" />
      </div>

      <div class="stats-card">
        <div class="stats-icon">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/>
            <path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/>
          </svg>
        </div>
        <div class="stats-label">冊数</div>
        <div class="stats-number">
          <span class="stats-count">{{ filteredBooks.length }}</span><span class="stats-unit">冊</span>
        </div>
      </div>
    </div>


    <table class="book-table">
      <thead>
        <tr>
          <th class="col-no">No.</th>
          <th class="col-date">貸出日</th>
          <th class="col-title">タイトル</th>
          <th class="col-author">著者</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(book, index) in displayedBooks" :key="book.title">
          <td class="no-cell">{{ formatNo(index) }}</td>
          <td class="date-cell">{{ book.borrowedAt }}</td>
          <td class="title-cell">{{ book.title }}</td>
          <td class="author-cell">{{ book.author }}</td>
        </tr>
      </tbody>
    </table>

    <footer class="footer">
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M2 4.5C2 3.67 2.67 3 3.5 3H10a3 3 0 0 1 3 3v15a3 3 0 0 0-3-3H3.5A1.5 1.5 0 0 1 2 16.5z"/>
        <path d="M22 4.5C22 3.67 21.33 3 20.5 3H14a3 3 0 0 0-3 3v15a3 3 0 0 1 3-3h6.5a1.5 1.5 0 0 0 1.5-1.5z"/>
      </svg>
      あなたの読書の記録が、未来のあなたの力になりますように。
    </footer>
  </div>
</template>
