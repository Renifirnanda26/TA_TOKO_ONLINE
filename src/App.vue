<script setup>
import { ref, computed } from 'vue'

// 1. Data produk rekuki
// Tambah produk minuman 
const products = ref([
  { id: 1, name: 'Dimsum Mentai', category: 'Makanan', price: 20000, image: '/etalase_makanan/Dimsumkuki.jpeg' },
  { id: 2, name: 'Donat Gembul', category: 'Makanan', price: 5000, image: '/etalase_makanan/Donatkuki.jpeg' },
  { id: 3, name: 'Aneka Katsu', category: 'Makanan', price: 12000, image: '/etalase_makanan/Katsu.jpeg' },
  { id: 4, name: 'Martabak Jowo', category: 'Makanan', price: 2500, image: '/etalase_makanan/Martabak.jpeg' },
  { id: 5, name: 'Mie Ayam', category: 'Makanan', price: 12000, image: '/etalase_makanan/Mieayam.jpeg' },
  { id: 6, name: 'Risol Gen Z', category: 'Makanan', price: 4000, image: '/etalase_makanan/Risolkuki.jpeg' },
  { id: 7, name: 'Matcha Latte', category: 'Minuman', price: 4000, image: '/etalase_minuman/Matcha_Latte.jpg' },
  { id: 8, name: 'Strawberry Milky', category: 'Minuman', price: 4000, image: '/etalase_minuman/Strawbery_Milky.jpg' },
  { id: 9, name: 'Caramel Frappuccino', category: 'Minuman', price: 4000, image: '/etalase_minuman/Caramel_Frappuccino.jpg' },
  { id: 10, name: 'Ice Tea', category: 'Minuman', price: 4000, image: '/etalase_minuman/Ice_Tea.jpg' },
  { id: 11, name: 'Lemon Tea', category: 'Minuman', price: 4000, image: '/etalase_minuman/Lemon_Tea.jpg' },
  { id: 12, name: 'Frappe Choco Milky', category: 'Minuman', price: 4000, image: '/etalase_minuman/Frappe_Choco.jpg' },
])


// 2.State untuk pencarian dan filter kategori produk
const searchQuery = ref('')
const selectedCategory = ref('Semua')

const categories = ['Semua', 'Minuman', 'Makanan']

// 3. Produk yang sudah difilter
const filteredProducts = computed(() => {
  return products.value.filter((product) => {
    const matchCategory =
      selectedCategory.value === 'Semua' || product.category === selectedCategory.value
    const matchSearch = product.name
      .toLowerCase()
      .includes(searchQuery.value.toLowerCase())
    return matchCategory && matchSearch
  })
})

// 4.Format harga Rupiah
const formatRupiah = (amount) => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0,
  }).format(amount)
}

// 5. Aksi sederhana saat tombol detail/beli diklik
const selectProduct = (product) => {
  alert(`Produk dipilih: ${product.name} (${formatRupiah(product.price)})`)
}
</script>

// Ini untuk mencantumkan header tokobuatan saya sendiri
<template>
  <div class="app">
    <!-- Header / Navbar -->
    <header class="navbar">
      <img
        src="/headertoko.png"
        alt="Header Toko"
        class="navbar-banner"
      />
    </header>

    <!-- Konten Utama -->
    <main class="container">
      <div class="toolbar">
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Cari nama produk..."
          class="search-input"
        />
        <div class="category-list">
          <button
            v-for="cat in categories"
            :key="cat"
            :class="['cat-btn', { active: selectedCategory === cat }]"
            @click="selectedCategory = cat"
          >
            {{ cat }}
          </button>
        </div>
      </div>

      <div v-if="filteredProducts.length > 0" class="grid">
        <div v-for="product in filteredProducts" :key="product.id" class="card">
          <div class="thumb">
           <img :src="product.image" :alt="product.name" class="product-img" />
        </div>
          <span class="category-tag">{{ product.category }}</span>
          <h2 class="title">{{ product.name }}</h2>
          <p class="price">{{ formatRupiah(product.price) }}</p>
          <button class="btn-primary" @click="selectProduct(product)">
            Pesan Sekarang
          </button>
        </div>
      </div>
      <p v-else class="empty-state">Tidak ada produk yang cocok.</p>
    </main>
  </div>
</template>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: system-ui, -apple-system, sans-serif;
}

body {
  background: #f3f4f6;
  color: #1f2937;
}

.navbar {
  background: #ffffff;
  padding: 0;
  display: block;
  position: static;
  top: 0;
  z-index: 10;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.08);
}

.navbar-banner {
  display: block;
  width: 100%;
  max-height: 200%;
  object-fit: cover;
}

.container {
  max-width: 1080px;
  margin: 2rem auto;
  padding: 0 1.25rem;
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 1rem;
  margin-bottom: 1.75rem;
}

.search-input {
  padding: 0.6rem 0.9rem;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  width: 100%;
  max-width: 280px;
  font-size: 0.95rem;
  background: #fff;
}

.category-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.cat-btn {
  padding: 0.45rem 0.9rem;
  border: 1px solid #059669;
  background: #fff;
  color: #059669;
  border-radius: 999px;
  cursor: pointer;
  font-weight: 600;
}

.cat-btn.active,
.cat-btn:hover {
  background: #059669;
  color: #fff;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(230px, 1fr));
  gap: 1.25rem;
}

.card {
  background: #fff;
  border-radius: 12px;
  padding: 1.25rem;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.06);
  display: flex;
  flex-direction: column;
}

.thumb {
  background: #f9fafb;
  padding: 0;
  border-radius: 8px;
  margin-bottom: 0.9rem;
  overflow: hidden;
  height: 150px;
}

.product-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}


.category-tag {
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  color: #6b7280;
}

.title {
  font-size: 1.05rem;
  margin: 0.25rem 0 0.4rem;
}

.price {
  font-weight: 700;
  color: #059669;
  margin-bottom: 1rem;
}

.btn-primary {
  margin-top: auto;
  width: 100%;
  padding: 0.65rem;
  border: none;
  border-radius: 8px;
  background: #059669;
  color: #fff;
  font-weight: 700;
  cursor: pointer;
}

.btn-primary:hover {
  background: #047857;
}

.empty-state {
  text-align: center;
  color: #6b7280;
  padding: 2.5rem 0;
}
</style>

// di line 12, awalnya saya pekai posisi header yang sticky, nah itu headernya tetap nempel/ngikut ke scroll pak, Tapi saya cari tau
// baiknya pakai static kalau mau headernya g ikut nempel pas digulir, jadi tetepstay di halaman awal atau posisi awal
// line 84 untuk ganti etalase produk menjadi ada foto produk saya, bukan hanya emoji
// line 190 saya rubah karna kalog dirubah hasilnya menyesuaikan foto nya sendiri, jadi g ketata di front end nya