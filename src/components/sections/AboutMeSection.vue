<template>
  <section class="relative bg-gray-950 w-full py-20 sm:py-24 overflow-hidden" aria-labelledby="about-heading">
    <div class="pointer-events-none absolute -top-40 -left-40 h-96 w-96 rounded-full bg-primary-500/10 blur-3xl" aria-hidden="true" />
    <div class="relative text-white px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start">
        <!-- Photo -->
        <div class="lg:col-span-5 lg:sticky lg:top-24">
          <figure class="relative">
            <div class="absolute -inset-4 rounded-[2rem] bg-gradient-to-br from-primary-500/25 via-primary-500/5 to-transparent blur-2xl" aria-hidden="true" />
            <div class="relative overflow-hidden rounded-3xl border border-gray-800 bg-gray-900 shadow-2xl">
              <img
                src="/images/about-geoffrey-fluttercon.jpg"
                alt="Geoffrey Erastus at a developer conference"
                width="1280"
                height="853"
                loading="lazy"
                decoding="async"
                class="w-full aspect-[4/5] sm:aspect-[4/3] lg:aspect-[4/5] object-cover object-[50%_45%] transition-transform duration-700 hover:scale-[1.03]"
              />
            </div>
          </figure>

          <!-- Quick facts -->
          <dl class="mt-6 grid grid-cols-3 gap-3">
            <div v-for="fact in facts" :key="fact.label" class="rounded-2xl border border-gray-800 bg-gray-900/60 px-3 py-4 text-center">
              <dt class="sr-only">{{ fact.label }}</dt>
              <dd class="font-display text-2xl font-bold text-white">{{ fact.value }}</dd>
              <dd class="mt-1 text-[11px] font-medium uppercase tracking-wider text-gray-500">{{ fact.label }}</dd>
            </div>
          </dl>
        </div>

        <!-- Copy -->
        <div class="lg:col-span-7 text-left">
          <p class="eyebrow">About me</p>
          <h2 id="about-heading" class="font-display text-3xl md:text-4xl lg:text-5xl font-bold tracking-tight text-white mb-5 text-balance">
            Full-stack engineer building products that <span class="text-primary-500">actually ship</span>.
          </h2>

          <ul class="flex flex-wrap gap-2 mb-8" aria-label="Focus areas">
            <li
              v-for="tag in focusAreas"
              :key="tag"
              class="rounded-full border border-gray-700/80 bg-gray-900/60 px-3 py-1 text-xs font-medium text-gray-300"
            >
              {{ tag }}
            </li>
          </ul>

          <div class="space-y-4 text-base text-gray-400 leading-relaxed max-w-2xl">
            <p>
              I’m a Full-Stack Software Engineer with <strong class="text-gray-200 font-semibold">5+ years</strong>
              designing, building and shipping production software end to end—Android and iOS apps, web platforms
              and admin dashboards, REST APIs and the backend services behind them. I turn product and business
              problems into reliable, scalable, user-focused systems, from Figma and architecture through testing,
              CI/CD and release.
            </p>
            <p>
              My work spans <strong class="text-gray-200 font-semibold">fintech, payments, POS and compliance</strong>
              (M-Pesa, SasaPay, KRA eTIMS), offline-first apps, certificate pinning and AI-powered features. Shipped
              products include MwananchiGo, Verido, Afre360, OutOut and Kile Kitabu, alongside web work like the
              WapiPay admin panel and Stanbest’s KRA and sales platform. Because I work across mobile, web and backend,
              I can own a feature from database to UI.
            </p>
            <p>
              You’ll usually find me at community events like FlutterCon and GDG meetups—learning, sharing, and
              meeting people building the next wave of African tech.
            </p>
          </div>

          <div class="mt-8 flex flex-wrap items-center gap-3">
            <EmailMenu subject="Let's work together">Work with me</EmailMenu>
            <a href="#latestWork" class="btn-ghost" @click.prevent="scrollTo('latestWork')">See my work</a>
          </div>

          <!-- Tech stack -->
          <div class="mt-14">
            <div class="flex items-end justify-between gap-4 mb-5">
              <h3 class="font-display text-xl font-semibold text-white">Tech stack</h3>
              <span class="text-xs text-gray-500">{{ skills.length }} tools &amp; skills</span>
            </div>
            <ul class="grid grid-cols-2 sm:grid-cols-3 gap-3">
              <li
                v-for="skill in displayedSkills"
                :key="skill.name"
                class="skill-card group flex items-center gap-3 rounded-xl border border-gray-800 bg-gray-900/60 p-3"
              >
                <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-lg bg-gray-950 ring-1 ring-gray-800">
                  <img
                    v-if="skill.icon"
                    :src="skill.icon"
                    alt=""
                    :class="skill.iconClass || 'h-6 w-6 object-contain'"
                    loading="lazy"
                  />
                  <span v-else class="text-[11px] font-bold text-primary-400" aria-hidden="true">{{ skill.initials }}</span>
                </span>
                <span class="min-w-0">
                  <span class="block truncate text-sm font-medium text-white group-hover:text-primary-300 transition-colors">{{ skill.name }}</span>
                  <span class="block text-[10px] font-medium uppercase tracking-wider text-gray-500">{{ skill.category }}</span>
                </span>
              </li>
            </ul>

            <button
              v-if="skills.length > initialCount"
              type="button"
              @click="toggleSkills"
              :aria-expanded="showAllSkills"
              class="btn-ghost mt-5"
            >
              {{ showAllSkills ? "Show less" : `Show all ${skills.length} skills` }}
              <svg class="h-4 w-4 transition-transform" :class="{ 'rotate-180': showAllSkills }" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" /></svg>
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from "vue";
import EmailMenu from "../EmailMenu.vue";

const icon = (slug, color = "FFFFFF") =>
  `https://cdn.simpleicons.org/${slug}/${color.replace("#", "")}`;

const skills = ref([
  { name: "Kotlin", category: "Mobile", icon: icon("kotlin", "7F52FF") },
  { name: "Flutter", category: "Mobile", icon: icon("flutter", "02569B") },
  { name: "Jetpack Compose", category: "Mobile", initials: "JC" },
  { name: "Kotlin Multiplatform", category: "Mobile", initials: "KMP" },
  { name: "React", category: "Frontend", icon: icon("react", "61DAFB") },
  { name: "Next.js", category: "Frontend", icon: icon("nextdotjs", "FFFFFF") },
  { name: "Tailwind CSS", category: "Frontend", icon: icon("tailwindcss", "06B6D4") },
  { name: "Node.js", category: "Backend", icon: icon("nodedotjs", "339933") },
  { name: "Java", category: "Backend", icon: icon("openjdk", "FFFFFF") },
  { name: "Spring Boot", category: "Backend", icon: icon("springboot", "6DB33F") },
  { name: "Python / Flask", category: "Backend", icon: icon("python", "3776AB") },
  { name: "Firebase", category: "Cloud", icon: icon("firebase", "FFCA28") },
  { name: "PostgreSQL", category: "Database", icon: icon("postgresql", "4169E1") },
  { name: "MySQL", category: "Database", icon: icon("mysql", "4479A1") },
  { name: "Docker", category: "DevOps", icon: icon("docker", "2496ED") },
  { name: "CI/CD", category: "DevOps", initials: "CI" },
  { name: "Figma", category: "Design", icon: icon("figma", "F24E1E") },
  { name: "M-Pesa / Payments", category: "Fintech", initials: "MP" },
  { name: "Prompt Engineering", category: "AI/ML", icon: "/image.png", iconClass: "h-10 w-10 object-contain transition-transform duration-300 group-hover:scale-110" },
  { name: "AI Automation", category: "Automation", icon: icon("langchain", "7FC8FF") },
  { name: "n8n", category: "Automation", icon: icon("n8n", "EA4B71") },
  { name: "REST APIs", category: "Backend", initials: "API" },
  { name: "Certificate Pinning", category: "Security", initials: "SEC" },
  { name: "Cross-platform", category: "Mobile", icon: icon("android", "3DDC84") },
]);

const facts = [
  { value: "5+", label: "Years" },
  { value: "40+", label: "Projects" },
  { value: "2", label: "App stores" },
];

const focusAreas = ["Mobile", "Web", "Backend & APIs", "Flutter", "Kotlin", "React / Next.js", "Node.js", "Fintech", "AI"];

const scrollTo = (id) => {
  const el = document.getElementById(id);
  if (el) window.scrollTo({ top: el.getBoundingClientRect().top + window.pageYOffset - 88, behavior: "smooth" });
};

const initialCount = 9;
const showAllSkills = ref(false);

const displayedSkills = computed(() =>
  showAllSkills.value ? skills.value : skills.value.slice(0, initialCount)
);

const toggleSkills = () => {
  showAllSkills.value = !showAllSkills.value;
};
</script>

<style scoped>
.skill-card {
  transition: transform 0.25s ease, border-color 0.25s ease, background-color 0.25s ease;
}
.skill-card:hover {
  transform: translateY(-3px);
  border-color: rgb(249 115 22 / 0.4);
  background-color: rgb(17 24 39 / 0.95);
}
</style>
