<template>
  <div class="app-container">
    <div class="purchase-modal">
      <!-- 标题 -->
      <div class="modal-header">
        <h2 class="modal-title">选择购买饵料</h2>
      </div>
      <!-- 分隔线 -->
      <div class="divider-line">
        <img src="/line.png" alt="分隔线" />
      </div>
      <!-- 选项网格 -->
      <div class="options-grid">
        <div
          v-for="option in purchaseOptions"
          :key="option.id"
          class="option-card"
          @click="selectOption(option)"
        >
          <!-- 图标占位符 -->
          <div class="icon-placeholder">
            <div class="icon-content">
              <img :src="'./component.png'" />
              <!-- 折扣标签 -->
              <div v-if="option.discount" class="discount-tag">
                <span class="discount-text">{{ option.discount }}</span>
              </div>
            </div>
          </div>

          <!-- 价格按钮 -->
          <div class="price-button">
            <span class="discount-text2">{{ option.price }}</span>
          </div>
        </div>
      </div>

      <!-- 底部提示 -->
      <div class="modal-footer">
        <p class="footer-text">6个饵料=垂钓次数*1</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

interface PurchaseOption {
  id: number;
  price: string;
  discount?: string;
}

const purchaseOptions = ref<PurchaseOption[]>([
  { id: 1, price: "1元", discount: "1个" },
  { id: 2, price: "10元", discount: "10个" },
  { id: 3, price: "100元", discount: "100个" },
  { id: 4, price: "300元", discount: "300个" },
  { id: 5, price: "500元", discount: "500个" },
  { id: 6, price: "1000元", discount: "1000个" },
]);

const selectOption = (option: PurchaseOption) => {
  console.log("选择了选项:", option);
  // 这里后续可以添加选择逻辑
};
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  width: 100vw;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  font-family: "Microsoft YaHei", sans-serif;
  box-sizing: border-box;
  margin: 0;
  position: fixed;
  top: 0;
  left: 0;
}

.purchase-modal {
  background: url("/background.png") no-repeat center center;
  background-size: cover;
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
  border: 2px solid #34495e;
  width: 1080px;
  height: 2559px;
}

.modal-header {
  text-align: center;
  margin-bottom: 62px;
  margin-top: 72px;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.modal-title {
  text-align: center;
  font-family: zihunlaozhaopai;
  font-weight: 400;
  font-size: 74px;
  color: #fae9cd;
  line-height: 83px;
  font-style: italic;
}

.divider-line {
  text-align: center;
  margin: 20px 0;
}

.divider-line img {
  max-width: 100%;
  height: auto;
}

.options-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
  margin-bottom: 104px;
}

.option-card {
  background: #34495e;
  border-radius: 12px;
  padding: 20px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid #4a5f7a;
  position: relative;
  overflow: hidden;
  width: 473px;
  height: 668px;
}

.option-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
  border-color: #f39c12;
}

.discount-tag {
  position: absolute;
  top: 25px;
  right: 20px;
  background-image: url("./yellow_label.png");
  background-size: contain;
  background-repeat: no-repeat;
  background-position: center;
  color: #8b4513;
  padding: 15px;
  font-size: 16px;
  font-weight: bold;
  width: 150px;
  height: 150px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-shadow: 2px 2px 4px rgba(255, 255, 255, 0.9);
  z-index: 20;
  box-sizing: border-box;
  text-align: center;
  line-height: 1;
}

.discount-text {
  transform: rotate(45deg) translate(-5px, -38px);
  font-family: HarmonyOS_Sans_SC_Bold;
  font-weight: 400;
  font-size: 36px;
  color: #5c3d12;
  line-height: 54px;
}

.icon-placeholder {
  margin-bottom: 15px;
}

.icon-content {
  position: relative;
  background: #34495e;
  border-radius: 8px;
  padding: 20px;
  margin: 0 auto;
  width: 446px;
  height: 448px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: inset 0 2px 5px rgba(0, 0, 0, 0.1);
  position: relative;
}

.icon-content img {
  max-width: 100%;
  max-height: 100%;
  width: 446px;
  height: 448px;
  object-fit: contain;
  border-radius: 4px;
}

.price-button {
  background-image: url("./btn.png");
  background-size: contain;
  background-repeat: no-repeat;
  background-position: center;
  color: white;
  width: 289px;
  height: 86px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 24px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
  transition: all 0.3s ease;
  border: none;
  cursor: pointer;
  margin: 35px auto 0 auto;
}
.discount-text2 {
  font-family: zihunlaozhaopai;
  font-weight: 400;
  font-size: 48px;
  color: #ffffff;
  line-height: 54px;
  font-style: italic;
}

.option-card:hover .price-button {
  filter: brightness(1.2) drop-shadow(0 0 10px rgba(255, 255, 255, 0.3));
  transform: scale(1.05);
}

.modal-footer {
  text-align: center;
  border-top: 1px solid #4a5f7a;
  padding-top: 20px;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.footer-text {
  color: #bdc3c7;
  font-size: 38.3px;
  margin: 0;
}

@media (max-width: 600px) {
  .purchase-modal {
    padding: 20px;
    margin: 10px;
  }

  .options-grid {
    grid-template-columns: 1fr;
    gap: 15px;
  }

  .modal-title {
    font-size: 20px;
  }
}
</style>
