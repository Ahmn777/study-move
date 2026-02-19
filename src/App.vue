
<template>
  <div>
    <HeaderSection/>
    <HeroSection/>
    <StatsSection/>
    <ServicesSection/>
    <UniversitiesSection/>
    <StudentsSection/>
    <FooterSection/>
  </div>
</template>

<script>
import HeaderSection from './components/HeaderSection.vue'
import HeroSection from './components/HeroSection.vue'
import StatsSection from './components/StatsSection.vue'
import ServicesSection from './components/ServicesSection.vue'
import UniversitiesSection from './components/UniversitiesSection.vue'
import StudentsSection from './components/StudentsSection.vue'
import FooterSection from './components/FooterSection.vue'

export default {
  components:{
    HeaderSection,HeroSection,StatsSection,ServicesSection,
    UniversitiesSection,StudentsSection,FooterSection
  }
}
</script>
