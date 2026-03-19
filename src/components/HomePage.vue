<template>
  <v-app theme="dark">
    <v-app-bar flat color="transparent" class="px-md-10">
      <v-app-bar-title class="text-h5 font-weight-black text-red-darken-2">
        MACFIT
      </v-app-bar-title>
      <v-spacer></v-spacer>
      <div class="hidden-sm-and-down">
        <v-btn variant="text">Classes</v-btn>
        <v-btn variant="text">Trainers</v-btn>
        <v-btn variant="text" class="mr-4">Membership</v-btn>
      </div>
      <v-btn color="red-darken-2" variant="flat" rounded="pill">Join Now</v-btn>
    </v-app-bar>

    <v-main>
      <v-img
        height="90vh"
        src="https://images.unsplash.com/photo-1540497077202-7c8a3999166f?auto=format&fit=crop&q=80"
        cover
        class="align-center text-white"
      >
        <div class="absolute-full bg-black-overlay"></div>
        <v-container>
          <v-row justify="center" align="center">
            <v-col cols="12" md="8" class="text-center position-relative">
              <h1 class="text-h2 text-md-h1 font-weight-black font-italic mb-4">
                NO <span class="text-red-darken-2">EXCUSES.</span><br />
                ONLY RESULTS.
              </h1>
              <p class="text-h6 text-grey-lighten-1 mb-8">
                Premium equipment, elite coaching, and a 24/7 facility designed for champions.
              </p>
              <div class="d-flex justify-center ga-4">
                <v-btn size="x-large" color="red-darken-2" rounded="sm">Get Started</v-btn>
                <v-btn size="x-large" variant="outlined" rounded="sm">View Schedule</v-btn>
              </div>
            </v-col>
          </v-row>
        </v-container>
      </v-img>

      <v-container py-16>
        <v-row class="text-center">
          <v-col v-for="(stat, i) in stats" :key="i" cols="6" md="3">
            <div class="text-h3 font-weight-bold text-red-darken-2">{{ stat.value }}</div>
            <div class="text-overline text-grey">{{ stat.label }}</div>
          </v-col>
        </v-row>
      </v-container>

      <v-container py-16>
        <h2 class="text-h4 font-weight-black text-center mb-12 uppercase">Choose Your Plan</h2>
        <v-row>
          <v-col v-for="plan in plans" :key="plan.title" cols="12" md="4">
            <v-card class="pa-6" border variant="outlined" hover>
              <div class="text-overline text-red-darken-2 font-weight-bold">{{ plan.subtitle }}</div>
              <div class="text-h4 mb-4 font-weight-black">{{ plan.title }}</div>
              <div class="text-h2 font-weight-black mb-6">{{ plan.price }}<span class="text-caption">/mo</span></div>
              <v-list density="compact" bg-color="transparent">
                <v-list-item v-for="feat in plan.features" :key="feat" :prepend-icon="'mdi-check-circle-outline'" :title="feat"></v-list-item>
              </v-list>
              <v-btn block color="red-darken-2" class="mt-8" variant="flat">Select Plan</v-btn>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
const stats = [
  { value: '24/7', label: 'Access' },
  { value: '45+', label: 'Trainers' },
  { value: '12', label: 'Locations' },
  { value: '10k', label: 'Members' },
];

const plans = [
  { title: 'Starter', subtitle: 'Basic', price: '$29', features: ['Gym Access', 'Locker Room', 'Free Wifi'] },
  { title: 'Pro', subtitle: 'Most Popular', price: '$59', features: ['All Gym Access', 'Group Classes', 'Personal Trainer'] },
  { title: 'Elite', subtitle: 'All Access', price: '$99', features: ['Private Coaching', 'Nutrition Plan', 'Recovery Spa'] },
];
</script>

<style scoped>
.bg-black-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to top, rgba(0,0,0,0.9) 0%, rgba(0,0,0,0.4) 100%);
}
</style>


