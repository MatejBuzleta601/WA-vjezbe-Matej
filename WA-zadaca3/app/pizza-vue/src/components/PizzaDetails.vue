<template>
    <div class="mx-auto min-h-screen p-8 bg-[url('/background.png')] bg-cover bg-center bg-no-repeat">
        <div class="max-w-3xl mx-auto bg-slate-800/85 backdrop-blur-sm rounded-2xl shadow-xl border border-slate-600 overflow-hidden text-white">
            <!-- Gumb za povratak -->
            <div class="p-4 border-b border-slate-700 flex justify-between items-center">
                <RouterLink
                    to="/"
                    class="px-4 py-2 rounded-lg bg-orange-500 hover:bg-orange-600 text-white text-sm font-semibold transition-all"
                >
                    ← Natrag na popis pizza
                </RouterLink>
            </div>

            <!-- Učitavanje ili greška -->
            <div v-if="loading" class="p-8 text-center text-slate-300">
                Učitavanje detalja pizze...
            </div>

            <div v-else-if="errorMessage" class="p-8 text-center text-red-300">
                {{ errorMessage }}
            </div>

            <!-- Prikaz detalja pizze -->
            <div v-else-if="pizza" class="p-6 sm:p-8">
                <div class="w-full h-64 sm:h-80 rounded-xl overflow-hidden mb-6 bg-slate-900">
                    <img :src="pizza.slika_url" :alt="pizza.naziv" @error="zamijeniSliku" class="w-full h-full object-cover" />
                </div>

                <h1 class="text-3xl font-bold text-orange-400 tracking-wide mb-4">
                    {{ pizza.naziv }}
                </h1>

                <div class="mb-6">
                    <h2 class="text-sm uppercase tracking-wider text-slate-400 font-semibold mb-2">Sastojci</h2>
                    <div class="flex flex-wrap gap-2">
                        <span
                            v-for="sastojak in pizza.sastojci"
                            :key="sastojak"
                            class="px-3 py-1 rounded-full bg-orange-500/20 border border-orange-400 text-orange-200 text-sm font-medium capitalize"
                        >
                            {{ sastojak }}
                        </span>
                    </div>
                </div>

                <div>
                    <h2 class="text-sm uppercase tracking-wider text-slate-400 font-semibold mb-3">Cjenik po veličinama</h2>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                        <div class="bg-slate-700/60 border border-slate-600 rounded-xl p-4 flex justify-between sm:flex-col sm:items-center">
                            <span class="text-slate-300 font-medium">Mala</span>
                            <span class="text-xl font-bold text-orange-400">€{{ pizza.cijene.mala }}</span>
                        </div>
                        <div class="bg-slate-700/60 border border-slate-600 rounded-xl p-4 flex justify-between sm:flex-col sm:items-center">
                            <span class="text-slate-300 font-medium">Srednja</span>
                            <span class="text-xl font-bold text-orange-400">€{{ pizza.cijene.srednja }}</span>
                        </div>
                        <div class="bg-slate-700/60 border border-slate-600 rounded-xl p-4 flex justify-between sm:flex-col sm:items-center">
                            <span class="text-slate-300 font-medium">Jumbo</span>
                            <span class="text-xl font-bold text-orange-400">€{{ pizza.cijene.jumbo }}</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useRoute } from 'vue-router';
import axios from 'axios';

const route = useRoute();
const pizza = ref(null);
const loading = ref(true);
const errorMessage = ref('');
const fallbackSlika = 'https://images.unsplash.com/photo-1574071318508-1cdbab80d002?auto=format&fit=crop&w=800&q=80';

function zamijeniSliku(event) {
    event.target.src = fallbackSlika;
}

async function fetchPizzaDetalji() {
    try {
        loading.value = true;
        const naziv = encodeURIComponent(route.params.naziv);
        const response = await axios.get(`http://localhost:3000/pizze/${naziv}`);
        pizza.value = response.data;
    } catch (error) {
        console.error('Greška pri dohvaćanju detalja pizze:', error);
        errorMessage.value = 'Tražena pizza nije pronađena ili je došlo do greške na serveru.';
    } finally {
        loading.value = false;
    }
}

onMounted(() => {
    fetchPizzaDetalji();
});
</script>