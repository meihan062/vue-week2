<script setup>
import { computed, ref, onMounted } from "vue";
import axios from "axios";
const logIn = ref(false);
const products = ref([]);
const apiBase = import.meta.env.VITE_API_BASE;
const apiPath = import.meta.env.VITE_API_PATH;
const user = ref({
  username: "",
  password: "",
});

const show = async () => {
  try {
    const response = await axios.post(`${apiBase}/admin/signin`, user.value);
    // 取出 Token 與到期時間
    const { token, expired } = response.data;

    // 將 Token 存入 Cookie，並設定到期時間與適用路徑
    document.cookie = `hexToken=${token}; path=/; expires=${new Date(expired).toUTCString()};`;

    // 設定 Axios 預設 Header，後續透過此 axios 發送的請求都會自動攜帶 Token
    axios.defaults.headers.common["Authorization"] = token;
    logIn.value = true;
  } catch (error) {
    console.log('message:', error.response?.data?.message);
  }
};

const detail = ref(null);
const totalCount = computed(() => {return products.value.filter((item) => item.num > 0).length});

const getProducts = async () => {
  try {
    const response = await axios.get(
      `${apiBase}/api/${apiPath}/admin/products`,
    );
    products.value = response.data.products;
  } catch (error) {
    console.error('message:', error.response?.data?.message);
  }
};

// 檢查 cookie 內的 token：驗證通過直接進產品頁，否則留在登入頁
const checkLogin = async () => {
  const token = document.cookie
    .split("; ")
    .find((row) => row.startsWith("hexToken="))
    ?.split("=")[1];

  if (!token) return;

  axios.defaults.headers.common.Authorization = token;

  try {
    await axios.post(`${apiBase}/api/user/check`);
    await getProducts()
    logIn.value = true;
  } catch (error) {
    console.error(error);
  }
};

// 元件畫面渲染完成後執行，適合做初始化與取得資料
onMounted(() => {
  checkLogin();
});
</script>

<template>
  <div v-if="!logIn" class="container logIn">
    <div class="row justify-content-center">
      <h1 class="h3 mb-3 font-weight-normal">請先登入</h1>
      <div class="col-8">
        <form @submit.prevent="show" id="form" class="form-signin">
          <div class="form-floating mb-3">
            <input
              v-model="user.username"
              type="email"
              class="form-control"
              id="username"
              placeholder="name@example.com"
              required
              autofocus
            />
            <label for="username">Email address</label>
          </div>
          <div class="form-floating">
            <input
              v-model="user.password"
              type="password"
              class="form-control"
              id="password"
              placeholder="Password"
              required
            />
            <label for="password">Password</label>
          </div>
          <button class="btn btn-lg btn-primary w-100 mt-3" type="submit">
            登入
          </button>
        </form>
      </div>
    </div>
    <p class="mt-5 mb-3 text-muted">&copy; 2021~∞ - 六角學院</p>
  </div>
  <template v-else>
    <div class="container">
      <div class="row py-3">
        <div class="col-md-6">
          <h2>產品列表</h2>
          <table class="table table-hover mt-4">
            <thead>
              <tr>
                <th width="150">產品名稱</th>
                <th width="120">原價</th>
                <th width="120">售價</th>
                <th width="150">是否啟用</th>
                <th width="120">查看細節</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in products" :key="item.id">
                <td width="150">{{ item.title }}</td>
                <td width="120">{{ item.origin_price }}</td>
                <td width="120">{{ item.price }}</td>
                <td width="150">
                  <span class="text-success" v-if="is_enabled = 1">啟用</span>
                  <span v-else>未啟用</span>
                </td>
                <td width="120">
                  <button
                    type="button"
                    class="btn btn-primary"
                    @click="detail = item"
                  >
                    查看細節
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
          <p>
            目前有<span>{{ totalCount }}</span
            >項產品
          </p>
        </div>
        <div class="col-md-6">
          <h2>單一產品細節</h2>
          <template v-if="detail">
            <div class="card mb-3">
              <img
                class="card-img-top primary-image"
                :src="detail.imageUrl"
                alt="主圖"
              />
              <div class="card-body">
                <h5 class="card-title">
                  {{ detail.title }}
                  <span class="badge bg-primary ms-2">{{
                    detail.category
                  }}</span>
                </h5>
                <p class="card-text">商品描述 : {{ detail.description }}</p>
                <p class="card-text">商品內容 : {{ detail.content }}</p>
                <div class="d-flex">
                  <p class="card-text me-2">{{ detail.price }}</p>
                  <p class="card-text text-secondary">
                    <del>{{ detail.origin_price }}</del>
                  </p>
                  元 / {{ detail.unit }}
                </div>
              </div>
            </div>
            <template v-if="detail">
              <img
                class="images m-2"
                :src="url"
                alt="副圖"
                v-for="url in detail.imagesUrl"
                :key="url"
              />
            </template>
          </template>
          <p v-if="!detail" class="text-secondary">請選擇一個商品查看</p>
        </div>
      </div>
    </div>
  </template>
</template>
