<template>
  <div
    :style="{ paddingBottom: odabrana_pizza ? '450px' : '2rem' }"
    class="mx-auto bg-linear-to-br min-h-screen pt-8 px-8 bg-[url('/background.png')] bg-cover bg-center bg-no-repeat transition-all duration-300"
  >
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 max-w-6xl mx-auto">
      <div
        v-for="pizza in pizze"
        :key="pizza.id"
        @click="odaberiPizzu(pizza)"
        :class="[
          'bg-inherit rounded-xl overflow-hidden cursor-pointer transition-all duration-300',
          odabrana_pizza?.naziv === pizza.naziv
            ? 'ring-4 ring-orange-300 shadow-lg shadow-orange-300/50 scale-[1.02]'
            : 'hover:scale-[1.01]',
        ]"
      >
        <div class="w-full h-48 flex items-center justify-center bg-inherit overflow-hidden rounded-xl">
          <img :src="pizza.slika_url" :alt="pizza.naziv" @error="zamijeniSliku" class="w-full h-full object-cover" />
        </div>

        <div class="p-6">
          <div class="flex items-center space-x-3 mb-4">
            <h2 class="text-lg font-bold text-orange-500 tracking-wide">{{ pizza.naziv }}</h2>
            <div class="flex space-x-2 flex-wrap gap-y-1">
              <div
                v-for="sastojak in pizza.sastojci"
                :key="sastojak"
                class="w-8 h-8 bg-orange-500 rounded-full flex items-center justify-center text-slate-50 font-semibold text-xs"
              >
                <v-icon :name="ikoneSastojaka[sastojak]" />
              </div>
            </div>
          </div>

          <div class="space-y-2">
            <div class="flex justify-between text-gray-700">
              <span class="font-medium">Mala</span>
              <span>€{{ pizza.cijene.mala }}</span>
            </div>
            <div class="flex justify-between text-gray-700">
              <span class="font-medium">Srednja</span>
              <span>€{{ pizza.cijene.srednja }}</span>
            </div>
            <div class="flex justify-between text-gray-700">
              <span class="font-medium">Jumbo</span>
              <span>€{{ pizza.cijene.jumbo }}</span>
            </div>
          </div>
          <div class="mt-4 pt-3 border-t border-gray-300/60 flex justify-end">
            <RouterLink
              :to="`/pizze/${encodeURIComponent(pizza.naziv)}`"
              @click.stop
              class="px-3 py-1.5 rounded-lg bg-orange-500 hover:bg-orange-600 text-white text-xs font-semibold tracking-wide transition-all"
            >
              Detalji →
            </RouterLink>
          </div>
        </div>
      </div>
    </div>

    <OrderFooter
      v-if="odabrana_pizza"
      :odabrana-pizza="odabrana_pizza"
      @close="odabrana_pizza = null"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import OrderFooter from './OrderFooter.vue';
import { addIcons } from 'oh-vue-icons';
import {
  GiTomato, GiCheeseWedge, GiSlicedMushroom, IoLeafSharp, CoHotjar,
  GiMilkCarton, GiBellPepper, LaPepperHotSolid, GiCannedFish, GiGarlic,
  FaBacon, GiHamShank
} from 'oh-vue-icons/icons';

addIcons(
  GiTomato, GiCheeseWedge, GiSlicedMushroom, IoLeafSharp, GiBellPepper,
  GiHamShank, LaPepperHotSolid, GiCannedFish, GiGarlic, FaBacon, CoHotjar, GiMilkCarton
);

const ikoneSastojaka = {
  rajčica: 'gi-tomato',
  sir: 'gi-cheese-wedge',
  gljive: 'gi-sliced-mushroom',
  bosiljak: 'io-leaf-sharp',
  paprika: 'gi-bell-pepper',
  šunka: 'gi-ham-shank',
  'feferoni ljuti': 'la-pepper-hot-solid',
  tunjevina: 'gi-canned-fish',
  'crveni luk': 'gi-garlic',
  panceta: 'fa-bacon',
  kulen: 'co-hotjar',
  vrhnje: 'gi-milk-carton'
};

const pizze = ref([]);
const odabrana_pizza = ref(null);
const fallbackSlika = 'https://images.unsplash.com/photo-1574071318508-1cdbab80d002?auto=format&fit=crop&w=800&q=80';

function zamijeniSliku(event) {
    event.target.src = fallbackSlika;
}

function odaberiPizzu(pizza) {
  odabrana_pizza.value = pizza;
}

async function fetchPizze() {
  try {
    const response = await axios.get('http://localhost:3000/pizze');
    pizze.value = response.data;
  } catch (error) {
    console.error('Greška pri dohvaćanju podataka o pizzama:', error);
  }
}

onMounted(() => {
  fetchPizze();
  window.addEventListener('keydown', (event) => {
    if (event.key === 'Escape') {
      odabrana_pizza.value = null;
    }
  });
});
</script>