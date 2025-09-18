<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import BarChart from "../components/Chart.vue";
import { ChevronDownIcon, ChevronUpIcon } from "@heroicons/vue/24/outline"; 

const isTop = ref(true);

const scrollHandler = () => {
  isTop.value = window.scrollY < window.innerHeight - 50;
};

const scrollAction = () => {
  if (isTop.value) {
    document.querySelector(".secondpage").scrollIntoView({ behavior: "smooth" });
  } else {
    document.querySelector(".firstpage").scrollIntoView({ behavior: "smooth" });
  }
};

onMounted(() => {
  window.addEventListener("scroll", scrollHandler);
});

onUnmounted(() => {
  window.removeEventListener("scroll", scrollHandler);
});
</script>

<template>
  <div class="firstpage">
    <div>
      <h1 class="title">ม.๑๑๒</h1>
      <p class="subtitle">
        “ผู้ใดหมิ่นประมาท ดูหมิ่น หรือแสดงความอาฆาตมาดร้าย พระมหากษัตริย์ พระราชินี รัชทายาท
        หรือผู้สำเร็จราชการแทนพระองค์ ต้องระวางโทษจำคุกตั้งแต่สามปีถึงสิบห้าปี”
      </p>
    </div>
  </div>

  <div class="secondpage">
    <div>
      <h2 class="chart-title">จำนวนคดีที่เกิดขึ้น</h2>
      <p class="chart-desc">
        มาตรา 112 มีการตีความการกระทำอย่างไร้ขอบเขต แต่ทุกคนสามารถถูกกล่าวหาให้ดำเนินคดีได้
        จึงมีการกล่าวหากันเป็นจำนวนมากในช่วงที่มีความขัดแย้งทางการเมืองหลังจากปี 2548 เป็นต้นมา
      </p>

      <div class="chart-placeholder">
        <BarChart />
      </div>

      <p class="chart-source">
        ที่มา: 
        <a href="https://freedom.ilaw.or.th/node/817" target="_blank" rel="noopener noreferrer">
          iLaw
        </a>
      </p>
    </div>
  </div>

  <button class="scroll-btn" @click="scrollAction">
    <ChevronDownIcon v-if="isTop" class="icon" />
    <ChevronUpIcon v-else class="icon" />
  </button>

  <section class="thirdpage">
    <h2 class="section-title">ความเห็นนักวิชาการ</h2>

    <div class="expert">
      <div class="expert-text">
        <p class="quote">
          “ปัญหาใหญ่มากๆ ของมาตรา 112 คือมันมีนโยบายที่ให้ใช้อย่างร้ายแรงที่สุด ให้เป็นความลับ มันทำให้ภาพลักษณ์ของระบบยุติธรรมในคดี 112 เป็นกฎหมายที่ไม่ชัดเจนแน่นอน กฎหมายไม่มีความโปร่งใส และไม่สมเหตุสมผล  ไม่ว่าต่อไปนี้คุณจะตัดสินคดีอื่น คดีไหนก็ตาม คนก็จะเกิดความไม่เชื่อถือ เกิดความสงสัยในการกระทำของสถาบันตุลาการ ถ้าเป็นอย่างนั้นสังคมไทยอยู่ไม่ได้”
        </p>
        <div class="expert-info">
          <img class="expert-photo" src="../components/images/person-1.png" alt="expert photo">
          <div class="expert-info-text">
            <p class="expert-name">ดร. เข็มทอง ต้นสกุลรุ่งเรือง</p>
            <p class="expert-position">คณะนิติศาสตร์ จุฬาลงกรณ์มหาวิทยาลัย</p>
          </div>
        </div>
      </div>
    </div>

    <div class="expert reverse">
      <div class="expert-text">
        <p class="quote">
          “เราสามารถมีระบอบประชาธิปไตยอันมีพระมหากษัตริย์ทรงเป็นประมุขได้ แต่เราก็สามารถทำให้กฏหมายนั้น มันไม่ขัดแย้งต่อหลักการพื้นฐาน สิทธิ และเสรีภาพของประชาชนในสังคมประชาธิปไตยได้ และนั่นก็ควรเป็นสิ่งที่ควรจะทำ”
        </p>
        <div class="expert-info expert-reverse">
          <div class="expert-info-text">
            <p class="expert-name">รองศาสตราจารย์ ดร. วาสนา วงศ์สุรวัฒน์</p>
            <p class="expert-position">คณะอักษรศาสตร์ ภาควิชาประวัติศาสตร์ จุฬาลงกรณ์มหาวิทยาลัย</p>
          </div>
          <img class="expert-photo" src="../components/images/person-2.png">
        </div>
      </div>
    </div>

    <div class="expert">
      <div class="expert-text">
        <p class="quote">
          “ควรมีบุคคลหรือองค์กรในระดับสูง ซึ่งไม่เกี่ยวกับพระมหากษัตริย์โดยทางหนึ่งทางใด อาจเป็นองค์กรที่มีอยู่แล้วเช่น อัยการสูงสุด รัฐมนตรีกระทรวงวัฒนธรรม นายกรัฐมนตรี หรือตั้งองค์กรใหม่ขึ้นกลั่นกรองก่อนจะอนุมัติให้ดำเนินคดีได้ อย่าปล่อยให้ใครๆ ก็สามารถตั้งตัวเป็นโจทย์ฟ้องร้องได้ และปล่อยให้ตำรวจชั้นผู้น้อยและอัยการชั้นผู้น้อย ต้องใช้วินิจฉัยของตนเองว่าจะดำเนินคดีหรือไม่ ซึ่งยากที่จะใช้อำนาจวินิจฉัยนั้นอย่างเที่ยงธรรม”
        </p>
        <div class="expert-info">
          <img class="expert-photo" src="../components/images/person-3.png">
          <div class="expert-info-text">
            <p class="expert-name">นิธิ เอียวศรีวงศ์</p>
            <p class="expert-position">อดีตอาจารย์ประจำภาควิชาประวัติศาสตร์ คณะมนุษยศาสตร์ มหาวิทยาลัยเชียงใหม่</p>
          </div>
        </div>
      </div>
      
    </div>
  </section>

  <div class="footer">
    © PU Dev Challenge - Developed by Natchanon Boonchu
  </div>
</template>

<style scoped>
.firstpage {
  width: 100vw;
  height: 100vh;
  background-color: black;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.title {
  font-size: 96px;
  color: white;
  margin: 0;
  font-family: 'IBM Plex Sans Thai', sans-serif;
  font-weight: 450;
}

.subtitle {
  font-size: 14px;
  font-family: 'IBM Plex Sans Thai', sans-serif;
  text-align: center;
  color: white;
  margin: 0 1rem;
  max-width: 100%;
  line-height: 1.5;
}

@media (min-width: 768px) {
  .title {
    font-size: 150px;
  }
  .subtitle {
    font-size: 18px;
    max-width: 700px;
  }
}

@media (min-width: 1024px) {
  .title {
    font-size: 164px;
  }
  .subtitle {
    font-size: 18px;
  }
}

.secondpage {
  background: white;
  color: black;
  padding: 3rem 2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.chart-title {
  font-family: 'IBM Plex Sans Thai', sans-serif;
  font-size: 32px;
  font-weight: bold;
  margin: 0 1rem 2rem 1rem;
  text-align: start;
}

.chart-desc {
  font-family: 'IBM Plex Sans Thai', sans-serif;
  margin: 0 1rem 1rem 1rem;
  line-height: 1.4;
  font-size: 14px;
  text-align: start;
}

.chart-placeholder {
  width: 100%;
  max-width: 100%;
  height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.chart-source {
  font-family: 'IBM Plex Sans Thai', sans-serif;
  margin-top: 1rem;
  font-size: 10px;
  text-align: center;
  color: black;
}

@media (min-width: 768px) {
  .secondpage {
    padding: 4rem 3rem;
  }
  .chart-title {
    font-size: 40px;
  }
  .chart-desc {
    font-size: 18px;
    max-width: 650px;
  }
  .chart-placeholder {
    height: 250px;
    max-width: 600px;
  }
  .chart-source {
    font-size: 12px;
  }
}

@media (min-width: 1024px) {
  .secondpage {
    padding: 5rem 5rem;
  }
  .chart-title {
    font-size: 40px;
  }
  .chart-desc {
    font-size: 18px;
  }
  .chart-placeholder {
    height: 300px;
    max-width: 600px;
  }
  .chart-source {
    font-size: 12px;
  }
}

.thirdpage {
  background-color: #000;
  color: #fff;
  padding: 4rem 2rem;
  display: flex;
  flex-direction: column;
}

@media (min-width: 768px) {
  .thirdpage {
    padding: 4rem 5rem;
  }
}

@media (min-width: 1024px) {
  .thirdpage {
    padding: 4rem 15rem;
  }
}

@media (min-width: 1440px) {
  .thirdpage {
    padding: 4rem 20rem;
  }
}

.section-title {
  font-family: 'IBM Plex Sans Thai', sans-serif;
  font-weight: 600;
  font-size: 40px;
  text-align: left;
  margin-bottom: 50px;
}

.expert {
  display: flex;
  flex-direction: row; 
  margin-bottom: 40px;
}

.expert.reverse {
  flex-direction: row-reverse;
  text-align: right;
}

.expert.reverse .expert-info {
  justify-content: flex-end;
}

.expert-text {
  flex: 1;
  font-family: 'IBM Plex Sans Thai', sans-serif;
  max-width: 600px;
}

.expert-info {
  display: flex;
  align-items: center;
  gap: 15px;
}

.expert-photo {
  width: 86px;
  height: 86px;
  object-fit: cover;
  border-radius: 50%;
}

.quote {
  font-size: 14px;
  font-family: 'IBM Plex Sans Thai', sans-serif;
  margin-bottom: 1rem;
}

.expert-name {
  font-size: 12px;
  font-weight: 600;
  margin: 0;
}

.expert-position {
  font-size: 12px;
  font-weight: 300;
  color: white;
  margin: 0;
}

@media (max-width: 768px) {
  .section-title {
    font-size: 32px;
    margin-bottom: 20px;
  }

  .quote {
    font-size: 14px;
  }

  .expert-name,
  .expert-position  {
    font-size: 10px;
  }

  .expert,
  .expert.reverse {
    flex-direction: column;
    text-align: center;
  }

  .expert-info {
    flex-direction: column;
  }

  .expert-info.expert-reverse {
    flex-direction: column-reverse;
  }

  .expert-photo {
    width: 64px;
    height: 64px;
  }
}

.footer {
  text-align: center;
  font-family: 'IBM Plex Sans Thai', sans-serif;
  font-size: 12px;
  color: darkgray;
  padding: 60px 0;
  background-color: #fff;
}

@media (max-width: 768px) {
  .footer {
    font-size: 10px;
    padding: 40px 0;
  }
}

.scroll-btn {
  position: fixed;
  bottom: 30px;
  right: 30px;
  width: 40px;
  height: 40px;
  border: 2px solid darkgray;
  border-radius: 50%;
  background: transparent;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.3s , border-color 0.3s ;
}

.icon {
  width: 30px;
  height: 30px;
  color: darkgray;
}

.scroll-btn:hover {
  transform: scale(1.1);
  border-color: darkgray;
}

.scroll-btn:hover .icon {
  transform: scale(1.1);
  color: darkgray;
}

</style>

<style>
html, body, #app {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
</style>

