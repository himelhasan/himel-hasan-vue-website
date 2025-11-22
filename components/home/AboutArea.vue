<script setup>
import CountUp from "vue-countup-v3";

const counter_data = [
  {
    id: 1,
    title: "Years Of Experience",
    count: 7,
    cls: "plus",
  },
  {
    id: 2,
    title: "Completed Projects",
    count: 1,
    cls: "k-plus",
  },
  {
    id: 3,
    title: "Client Satisfactions",
    count: 90,
    cls: "percent",
  },
];
</script>

<template>
  <ClientOnly>
    <section id="about" class="about-area">
      <div class="container">
        <div class="row">
          <!-- START ABOUT TEXT DESIGN AREA -->
          <div class="col-lg-3 col-sm-3">
            <h2 class="about-pre-title">About Me</h2>
          </div>
          <div class="col-lg-9 col-sm-9">
            <div class="about-content-part wow fadeInUp delay-0-2s">
              <p>
                I’m Himel Hasan, a web developer with years of experience building websites for
                agencies across WordPress, Wix, Shopify, ClickFunnels, Funnelish, GHL, and Webflow.
                My work started with front-end development, and over time I’ve focused on creating
                fast, stable, and easy-to-manage sites that agencies can confidently deliver to
                their clients.
              </p>
            </div>
            <!-- START COUNTER DESIGN AREA -->
            <div class="hero-counter-area d-flex justify-content-between wow fadeInUp delay-0-4s">
              <div
                v-for="(counter, i) in counter_data"
                :key="i"
                class="counter-item counter-text-wrap">
                <span :class="`count-text d-flex justify-content-center ${counter.cls}`">
                  <count-up :end-val="counter.count"></count-up>
                </span>
                <span class="counter-title">{{ counter.title }}</span>
              </div>
            </div>
            <!-- / END COUNTER DESIGN AREA -->
          </div>
          <!-- / END ABOUT TEXT DESIGN AREA -->
        </div>
      </div>
    </section>
  </ClientOnly>
</template>
