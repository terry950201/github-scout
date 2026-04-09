<script setup>
import { ref } from 'vue'

// 建立一個「盒子」，用來裝使用者打的 GitHub 名字
const userNameBox = ref('')

// 建立一個「盒子」，用來裝 GitHub 回傳的資料（照片、名字等）
const github用戶資料 = ref(null)

// 建立一個「盒子」，用來裝前三名的專案
const 前三名專案 = ref([])

// 建立一個「盒子」，用來記錄「現在在打電話嗎？」
const 正在打電話 = ref(false)

// 建立一個「盒子」，用來記錄「有沒有人」
// null = 還沒查，true = 有這個人，false = 沒有這個人
const 查詢結果 = ref(null)

async function 當按鈕被碰時() {
  // 如果名字是空的，就不要打電話
  if (!userNameBox.value) return
  
  // 改成「正在打電話中」
  正在打電話.value = true
  
  // 先把之前的資料清掉
  github用戶資料.value = null
  前三名專案.value = []
  查詢結果.value = null
  
  try {
    // ===== 第一通電話：問 GitHub「這個人存在嗎？」 =====
    const 用戶回應 = await fetch('https://api.github.com/users/' + userNameBox.value)
    
    // 如果電話打通但對方說「查無此人」（HTTP 狀態 404）
    if (!用戶回應.ok) {
      查詢結果.value = false  // 標記為「找不到」
      正在打電話.value = false
      return  // 結束，不要繼續
    }
    
    // 把用戶資料轉成 JSON 格式
    const 用戶資料 = await 用戶回應.json()
    
    // 把資料放進盒子裡
    github用戶資料.value = 用戶資料
    查詢結果.value = true  // 標記為「找到了」
    
    // ===== 第二通電話：問 GitHub「這個人有哪些專案？」 =====
    const 專案回應 = await fetch(
      'https://api.github.com/users/' + userNameBox.value + '/repos?sort=stargazers&per_page=100'
    )
    const 所有專案 = await 專案回應.json()
    
    // 用「複製機」取前三名
    前三名專案.value = 所有專案.slice(0, 3)
    
  } catch (錯誤) {
    // 如果打電話失敗
    查詢結果.value = false
  }
  
  // 打完電話了
  正在打電話.value = false
}
</script>

<template>
  <div class="container">
    <h1>🔍 GitHub 偵察機</h1>
    
    <input 
      v-model="userNameBox"
      type="text" 
      placeholder="輸入 GitHub 用戶名稱..."
    />
    
    <button @click="當按鈕被碰時" :disabled="正在打電話">
      {{ 正在打電話 ? '打電話中...' : '搜尋' }}
    </button>
    
    <!-- 「顯示/隱藏開關」：如果查不到人，就顯示這個 -->
    <div v-if="查詢結果 === false" class="查無此人">
      😢 查無此人，請確認名字是否正確
    </div>
    
    <!-- 「顯示/隱藏開關」：如果找到人，就顯示資料 -->
    <div v-if="github用戶資料" class="結果">
      <img :src="github用戶資料.avatar_url" alt="大頭照" width="150">
      <h2>{{ github用戶資料.name }}</h2>
      <p>{{ github用戶資料.bio }}</p>
      
      <!-- 顯示前三名的專案 -->
      <div v-if="前三名專案.length > 0" class="專案區塊">
        <h3>⭐ 最熱門的專案</h3>
        <!-- 「複製機」：複製三份，分別顯示前三名 -->
        <div v-for="專案 in 前三名專案" :key="專案.id" class="專案">
          <a :href="專案.html_url" target="_blank">{{ 專案.name }}</a>
          <span>⭐ {{ 專案.stargazers_count }}</span>
        </div>
      </div>
      
      <div v-else class="無專案">
        這個用戶還沒有公開的專案
      </div>
    </div>
  </div>
</template>

<style>
.container {
  text-align: center;
  padding: 50px;
}

input {
  padding: 10px;
  font-size: 18px;
  width: 250px;
}

button {
  padding: 10px 20px;
  font-size: 18px;
  margin-left: 10px;
  cursor: pointer;
}

.結果 {
  margin-top: 30px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 10px;
}

.結果 img {
  border-radius: 50%;
}

.查無此人 {
  margin-top: 30px;
  color: red;
  font-size: 20px;
}

.專案區塊 {
  margin-top: 20px;
  text-align: left;
  padding: 15px;
  background: #f5f5f5;
  border-radius: 10px;
}

.專案 {
  display: flex;
  justify-content: space-between;
  padding: 10px;
  margin: 5px 0;
  background: white;
  border-radius: 5px;
}

.專案 a {
  color: #0366d6;
  text-decoration: none;
}

.無專案 {
  margin-top: 20px;
  color: #666;
}
</style>
