<script setup lang="ts">
import { site } from '~~/content/site'

const resumeUrl = assetUrl('/resume.pdf')
usePageSeo({ description: site.description })
</script>

<template>
  <div class="home">
    <section class="home-hero">
      <hgroup>
        <h1 class="home-hero__title">
          <span class="segment segment--first">Michael</span>
          <span class="segment segment--second">Moreno</span>
        </h1>
        <p class="home-hero__description">
          The portfolio site of Portland-based full-stack software engineer Michael Moreno
        </p>
      </hgroup>
    </section>
    <section class="home-about reveal-links">
      <h2 class="home-about__title">
        About me
      </h2>
      <div class="home-about__content">
        <p>Greetings! I'm Michael, a full-stack developer in the PNW who's interested in creating applications that are thoughtful, functional, and accessible to all.</p>
        <div>
          <h3>What I know</h3>
          <ul>
            <li>JavaScript & TypeScript</li>
            <li>HTML & CSS</li>
            <li>React.js & Vue.js</li>
            <li>Java</li>
            <li>Python</li>
            <li>PHP</li>
            <li>Spring Boot</li>
            <li>Web Content Accessibility Guidelines 2.1 (WCAG)</li>
            <li>AWS</li>
          </ul>
        </div>
        <div>
          <h3>Where to find me</h3>
          <ul>
            <li><a :href="site.contact.githubUrl">GitHub</a></li>
            <li><a :href="resumeUrl">Resume</a></li>
            <li><a :href="site.contact.linkedinUrl">LinkedIn</a></li>
          </ul>
        </div>
      </div>
    </section>
    <section class="home-projects reveal-links">
      <h2 class="home-projects__title">
        Projects
      </h2>
      <div class="home-projects__content">
        <article class="home-projects__article">
          <h3>OverCaffeinated</h3>
          <p>
            A mobile and web app that is currently in development to help users track their caffeine consumption.
            As someone who loves a good cup of coffee no matter the time of day, I wanted to create an app that would allow me
            to engage with something that I love while being responsible with how I consume it.
            Utilizes Expo and will eventually support React Native to allow users
            to log their caffeine consumption at their own convenience.
          </p>
          <a href="https://github.com/moreno-m2698/OverCaffeinated">OverCaffeinated</a>
        </article>
        <article class="home-projects__article">
          <h3>Fjords</h3>
          <p>
            A full-stack application that uses React and Java Spring Boot to read API data from the Riot Games API. Delivers a user's historic match data
            and performance statistics per match.
          </p>
          <a href="https://github.com/moreno-m2698/Fjords">Fjords</a>
        </article>
        <article class="home-projects__article">
          <h3>WatchSama</h3>
          <p>
            A Discord bot originally created using Python and then rewritten to JavaScript with the assistance of AI. This application was inspired by my dear friends
            from college and the numerous watch parties that we've had over the years. This bot wraps around the MyAnimeList API and helps users search for new shows and
            track their watch progress from Discord.
          </p>
          <a href="https://github.com/moreno-m2698/Watchsama">WatchSama</a>
        </article>
      </div>
    </section>
  </div>
</template>

<style scoped src="../assets/css/pages/index.css"></style>
