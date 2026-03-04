<script lang="ts" setup name="AppFooter"></script>
<template>
  <footer class="app_footer">
    <div class="container">
      <div class="footer_box">
        <div class="left">
          <div class="logo">
            <img src="@/assets/images/logo.png" alt="" srcset="" />
            <div class="title">META ASSETS</div>
          </div>
          <div class="desc">@2026 META ASSETS. All rights reserved.</div>
        </div>
        <div class="right">
          <div class="text_box">
            <div class="top_text">Products</div>
            <div class="other">Home</div>
            <div class="other">Dashboard</div>
            <div class="other">Provide Liquidity</div>
            <div class="other">Docs</div>
          </div>
          <div class="text_box">
            <div class="top_text">Community</div>
            <div class="other">Twitter</div>
            <div class="other">Telegram</div>
            <div class="other">Telegram Channel</div>
            <div class="other">Discord</div>
          </div>
          <div class="text_box">
            <div class="top_text">Contact Us</div>
            <div class="other">Email</div>
            <div class="other">Privacy Policy</div>
            <div class="other">Terms of Use</div>
            <div class="other"></div>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped lang="less">
.app_footer {
  background: var(--bg-primary, #0d0d0d);
  width: 100%;
  min-height: 347px;
  padding-top: 80px;
  padding-bottom: 80px;
  gap: 96px;
  angle: 0 deg;
  opacity: 1;
  border-top-width: 1px;

  .container {
    height: 100%;
    max-width: 976px;
    display: flex;
    justify-content: center;
    align-items: center;
    .footer_box {
      width: 100%;
      height: 100%;
      display: flex;
      justify-content: space-between;
      .left {
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        align-items: start;
        height: 100%;
        .logo {
          img {
            width: 40px;
            height: 40px;
          }
          display: flex;
          flex-direction: column;
          gap: 24px;
          font-family: Inter;
          font-weight: 400;
          font-style: Regular;
          font-size: 16px;
          leading-trim: NONE;
          line-height: 24px;
          letter-spacing: 0px;
        }
        .desc {
          color: var(--text-secondary, #8f8f8f);
          font-family: Inter;
          font-weight: 400;
          font-style: Regular;
          font-size: 13px;
          leading-trim: NONE;
          line-height: 21px;
          letter-spacing: 0px;
        }
      }
      .right {
        display: flex;
        gap: 48px;
        height: 100%;
        .text_box {
          display: flex;
          flex-direction: column;
          justify-content: space-between;
          .top_text {
            font-family: PingFang SC;
            font-weight: 500;
            font-style: Medium;
            font-size: 13px;
            leading-trim: NONE;
            line-height: 22px;
            letter-spacing: 0px;
            vertical-align: middle;
          }
          .other {
            font-family: PingFang SC;
            font-weight: 500;
            font-style: Medium;
            font-size: 14px;
            leading-trim: NONE;
            line-height: 100%;
            letter-spacing: 0.2px;
            vertical-align: middle;
            color: #9c9c9d;
          }
        }
      }
    }
  }
}
</style>
