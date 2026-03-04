<script setup lang="ts" name="HomeView">
import AnimFrame from "@/components/AnimFrame.vue";
const copyText = async (text: string) => {
  try {
    await navigator.clipboard.writeText(text);
    console.log("复制成功");
  } catch (err) {
    console.error("复制失败", err);
  }
};
</script>
<template>
  <div class="home_view">
    <div style="width: 100vw; height: 100vh">
      <AnimFrame />
    </div>
    <div class="container">
      <div class="tpbox">
        <div class="green_text">Unlock DeFi with Our app</div>
        <div class="hone_title">The App</div>
        <div class="hone_text">
          META ASSETS unifies social, blockchain, and all essential user
          features into one seamless app experience.
        </div>
        <div class="phone_box">
          <div class="img_little">
            <img src="@/assets/images/tp1.png" alt="" srcset="" />
          </div>
          <div class="img_center">
            <img src="@/assets/images/tp2.png" alt="" srcset="" />
          </div>
          <div class="img_little">
            <img src="@/assets/images/tp3.png" alt="" srcset="" />
          </div>
        </div>
        <div class="fun_box">
          <div class="fun_s_box">
            <div class="img">
              <img src="@/assets/images/ttsvg1.png" alt="" srcset="" />
            </div>
            <div class="fun_s_box_title">Chat with friends</div>
            <div class="fun_s_box_text">
              Real-NFTs create verifiable links between physical mining and
              blockchain assets.
            </div>
          </div>
          <div class="fun_s_box">
            <div class="img">
              <img src="@/assets/images/ttsvg2.png" alt="" srcset="" />
            </div>
            <div class="fun_s_box_title">Activity</div>
            <div class="fun_s_box_text">
              Our cross-chain relay ensures a vibrant and engaging platform
              experience.
            </div>
          </div>
          <div class="fun_s_box">
            <div class="img">
              <img src="@/assets/images/ttsvg3.png" alt="" srcset="" />
            </div>
            <div class="fun_s_box_title">Red Packets</div>
            <div class="fun_s_box_text">
              Liquid Hash unlocks DeFi composability with verifiable mining
              yields.
            </div>
          </div>
          <div class="fun_s_box">
            <div class="img">
              <img src="@/assets/images/ttsvg4.png" alt="" srcset="" />
            </div>
            <div class="fun_s_box_title">The Community</div>
            <div class="fun_s_box_text">We foster a vibrant community</div>
          </div>
        </div>
      </div>
    </div>
    <div class="container2">
      <div class="scarbox">
        <div class="green_text">Technical Documentation</div>
        <div class="scar_title">Docs</div>
        <div class="blackcar_box">
          <div class="car_gree">
            <div class="text_number">[1]</div>
            <div class="text_title">Doc1</div>
          </div>
          <div class="car_white">
            <div class="text_number">[2]</div>
            <div class="text_title">Doc2</div>
          </div>
          <div class="car_white">
            <div class="text_number">[3]</div>
            <div class="text_title">Doc3</div>
          </div>
          <div class="car_white">
            <div class="text_number">[4]</div>
            <div class="text_title">Doc4</div>
          </div>
          <div class="car_gree">
            <div class="text_number">[5]</div>
            <div class="text_title">More</div>
          </div>
        </div>
        <div class="scar_title_2">
          META ASSETS: Seamless, secure Bitcoin transfers across any blockchain.
        </div>
        <div class="scar_text_box">
          <div class="text_numtonum">[1] - [2]</div>
          <div class="text_title">
            Rig Verification: Verify hardware ownership.
          </div>
          <div class="text_text">
            Smart Contract Audits: Seamlessly integrate policy checks and
            compliance.
          </div>
        </div>
        <div class="scar_text_box">
          <div class="text_numtonum">[2] - [3]</div>
          <div class="text_title">
            Real-Time Data: Get precise market insights.
          </div>
          <div class="text_text">
            Intelligent Alert System: Monitor and detect anomalies from diverse
            sources.
          </div>
        </div>
        <div class="scar_text_box">
          <div class="text_numtonum">[3] - [4]</div>
          <div class="text_title">
            Yield Tokens: Tokenize assets for high yield.
          </div>
          <div class="text_text">
            Automated Chain Swaps: Effortlessly convert BTC to iBTC and back.
          </div>
        </div>
        <div class="scar_text_box">
          <div class="text_numtonum">[4] - [5]</div>
          <div class="text_title">More</div>
          <div class="text_text">
            Diverse Financial Tools: Explore staking, yield pools, and more
            investment options.
          </div>
        </div>
      </div>
    </div>
    <div class="container3">
      <div class="bgc_abs">
        <img src="@/assets/images/meta_assets.png" alt="" />
      </div>
      <div class="fbox">
        <div class="logo">
          <img src="@/assets/images/logo.png" alt="" srcset="" />
        </div>
        <div class="fbox_title">Share</div>
        <div class="icon_box">
          <div class="icon_box_item">
            <img src="@/assets/images/twitter.png" alt="" srcset="" />
          </div>
          <div class="icon_box_item">
            <img src="@/assets/images/tg.png" alt="" srcset="" />
          </div>
          <div class="icon_box_item">
            <img src="@/assets/images/insg.png" alt="" srcset="" />
          </div>
          <div class="icon_box_item">
            <img src="@/assets/images/fsb.png" alt="" srcset="" />
          </div>
          <div class="icon_box_item">
            <img src="@/assets/images/www.jpg" alt="" srcset="" />
          </div>
          <div class="icon_box_item">
            <img src="@/assets/images/wsapp.jpg" alt="" srcset="" />
          </div>
        </div>
        <div class="search">
          <div class="search_text">
            https://a4f07e56-54ba-43fd-bda7-d48d43f39b6b-figmaiframepreview.figma.site/preview_page_v2.html
          </div>
          <div
            class="copy_btn"
            @click="
              copyText(
                'https://a4f07e56-54ba-43fd-bda7-d48d43f39b6b-figmaiframepreview.figma.site/preview_page_v2.html'
              )
            "
          >
            <img src="@/assets/images/copy.png" alt="" /> Cope Link
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<style scoped lang="less">
.home_view {
  background: #0d0d0d;
  // min-height: calc(100vh - 64px - 100px);
  .green_text {
    font-family: Inter;
    font-weight: 500;
    font-style: Medium;
    font-size: 14px;
    leading-trim: NONE;
    line-height: 100%;
    letter-spacing: 0px;
    text-align: center;
    text-transform: uppercase;
    color: #10f3b7;
  }
  .container {
    max-width: 976px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    gap: 20px;

    .tpbox {
      padding-top: 80px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      align-items: start;

      .hone_title {
        padding-top: 16px;
        font-family: Inter;
        font-weight: 600;
        font-style: Semi Bold;
        font-size: 40px;
        leading-trim: NONE;
        line-height: 100%;
        letter-spacing: 0px;
      }
      .hone_text {
        padding-top: 48px;
        font-family: Inter;
        font-weight: 400;
        font-style: Regular;
        font-size: 16px;
        leading-trim: NONE;
        line-height: 24px;
        letter-spacing: 0px;
        color: var(--text-secondary, #8f8f8f);
      }
      .phone_box {
        width: 100%;
        padding-top: 24px;
        display: flex;
        justify-content: space-between;
        align-items: end;
        padding-bottom: 50px;
        border-bottom: 0.5px solid #c4c3c334;
        gap: 20px;
        .img_little {
          max-width: 260px;
          position: relative;
          img {
            width: 100%;
            height: 100%;
          }
          &::after {
            content: "";
            display: block;
            width: 100%;
            height: 50px;
            position: absolute;
            background: linear-gradient(
              to top,
              /* 底部颜色 */ #0d0d0d 60%,
              /* 过渡 */ #0f2f1a00 100% /* 顶部颜色 */
            );
            bottom: -30px;
            left: 0;
          }
        }
        .img_center {
          position: relative;
          max-width: 285px;
          img {
            width: 100%;
            height: 100%;
          }
          &::after {
            content: "";
            display: block;
            width: 100%;
            height: 50px;
            position: absolute;
            background: linear-gradient(
              to top,
              /* 底部颜色 */ #0d0d0d 60%,
              /* 过渡 */ #0f2f1a00 100% /* 顶部颜色 */
            );
            bottom: -30px;
            left: 0;
          }
        }
      }
      .fun_box {
        padding: 50px 0 50px 0;
        width: 100%;
        display: flex;
        justify-content: space-between;
        flex-wrap: wrap;
        gap: 20px;
        .fun_s_box {
          // flex: 50%;
          min-width: 448px;
          display: flex;
          flex-direction: column;
          justify-content: center;
          align-items: start;
          gap: 12px;
          .img {
            max-width: 100px;
            img {
              width: 32;
              height: 32;
              angle: 0 deg;
              opacity: 1;
            }
          }
          .fun_s_box_title {
            font-family: Inter;
            font-weight: 500;
            font-style: Medium;
            font-size: 20px;
            leading-trim: NONE;
            line-height: 28px;
            letter-spacing: 0px;
          }
          .fun_s_box_text {
            font-family: Inter;
            font-weight: 400;
            font-style: Regular;
            font-size: 12px;
            leading-trim: NONE;
            line-height: 20px;
            letter-spacing: 0px;
            color: var(--text-secondary, #8f8f8f);
          }
        }
      }
    }
  }
  .container2 {
    background: var(--bg-secondary, #181818);
    padding-top: 80px;
    padding-bottom: 80px;
    .scarbox {
      max-width: 976px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      align-items: start;
      .scar_title {
        padding-top: 16px;
        font-family: Inter;
        font-weight: 600;
        font-style: Semi Bold;
        font-size: 48px;
        leading-trim: NONE;
        line-height: 100%;
        letter-spacing: 0px;
        text-align: center;
      }
      .blackcar_box {
        margin-top: 48px;
        height: 254px;
        gap: 8px;
        angle: 0 deg;
        opacity: 1;
        border-radius: 8px;
        border-width: 1px;
        border-style: solid;
        border-color: #c4c3c334;
        padding: 40px;
        background: var(--bg-primary, #0d0d0d);
        width: 100%;
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 32px;
        .car_gree {
          background: #38c354;
          flex: 1;
          height: 100%;
          gap: 8px;
          display: flex;
          flex-direction: column;
          gap: 8px;
          angle: 0 deg;
          opacity: 1;
          border-radius: 4px;
          border-width: 1px;
          padding: 16px;
          font-family: Inter;
          font-weight: 600;
          font-style: Semi Bold;
          font-size: 20px;
          leading-trim: NONE;
          line-height: 150%;
          letter-spacing: 0px;
        }
        .car_white {
          background: var(--interactive-bg-primary-hover, #ffffffcc);
          flex: 1;
          height: 100%;
          display: flex;
          flex-direction: column;
          gap: 8px;
          angle: 0 deg;
          opacity: 1;
          border-radius: 4px;
          border-width: 1px;
          padding: 16px;
          font-family: Inter;
          font-weight: 600;
          font-style: Semi Bold;
          font-size: 20px;
          leading-trim: NONE;
          line-height: 150%;
          letter-spacing: 0px;
          color: #0d0d0d;
        }
      }
      .scar_title_2 {
        padding: 24px 0 24px 0;
      }
      .scar_text_box {
        display: flex;
        width: 100%;
        padding: 0 40px;
        align-items: center;
        gap: 24px;
        height: 69px;
        border-bottom: 1px solid #c4c3c334;
        .text_numtonum {
          color: #10f3b7;
          font-family: Inter;
          font-weight: 500;
          font-style: Medium;
          font-size: 14px;
          leading-trim: NONE;
          line-height: 22px;
          letter-spacing: 0px;
          text-align: center;
          text-transform: uppercase;
          white-space: nowrap;
        }
        .text_title {
          max-width: 280px;
          width: 100%;
          font-family: Inter;
          font-weight: 500;
          font-style: Medium;
          font-size: 14px;
          leading-trim: NONE;
          line-height: 22px;
          letter-spacing: 0px;
        }
        .text_text {
          color: var(--text-secondary, #8f8f8f);
          font-family: Inter;
          font-weight: 400;
          font-style: Regular;
          font-size: 14px;
          leading-trim: NONE;
          line-height: 22px;
          letter-spacing: 0px;
        }
      }
    }
  }
  .container3 {
    position: relative;
    background: linear-gradient(180deg, #000000 5%, #001704 100%);
    width: 100%;
    height: 448px;
    .bgc_abs {
      min-width: 930px;
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
    }
    .fbox {
      height: 100%;
      max-width: 976px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      gap: 20px;
      .logo {
        img {
          width: 40px;
          height: 40px;
        }
      }
      .icon_box {
        display: flex;
        gap: 16px;
        .icon_box_item {
          border-radius: 5px;
          overflow: hidden;
        }
      }
      .search {
        width: 360px;
        height: 36px;
        padding-top: 8px;
        padding-right: 16px;
        padding-bottom: 8px;
        padding-left: 16px;
        gap: 16px;
        angle: 0 deg;
        opacity: 1;
        border-radius: 4px;
        border-width: 1px;
        background: var(--icon-primary, #ffffff);
        display: flex;
        .search_text {
          font-family: Inter;
          font-weight: 400;
          font-style: Regular;
          font-size: 14px;
          leading-trim: NONE;
          line-height: 20px;
          letter-spacing: -0.15px;
          color: var(--text-inverted, #0d0d0d);
          //超出省略
          white-space: nowrap;
          overflow: hidden;
          text-overflow: ellipsis;
        }
        .copy_btn {
          display: flex;
          gap: 8px;
          padding-right: 20px;
          font-family: Inter;
          font-weight: 500;
          font-style: Medium;
          font-size: 14px;
          leading-trim: NONE;
          line-height: 20px;
          letter-spacing: -0.15px;
          text-align: center;
          color: var(--text-inverted, #0d0d0d);
          //文字不换行
          white-space: nowrap;
        }
      }
    }
  }
}
</style>
