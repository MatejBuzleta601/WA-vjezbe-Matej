<template>
    <footer class="fixed bottom-0 left-0 right-0 bg-slate-700 backdrop-blur-sm border-t border-slate-600 shadow-xl p-4 sm:p-6 text-white z-50">
        <button class="absolute top-2 right-2 text-slate-300 hover:text-white text-xl font-bold cursor-pointer" @click="emit('close')">×</button>

        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4 sm:gap-6">
            <!-- Slika i naziv pizze -->
            <div class="flex flex-col items-center text-center sm:flex-row sm:items-center sm:text-left gap-2 w-full sm:w-auto">
                <img
                    :src="odabranaPizza.slika_url"
                    :alt="odabranaPizza.naziv"
                    @error="zamijeniSliku"
                    class="w-12 h-12 sm:w-16 sm:h-16 rounded-lg object-cover shadow-md shadow-black/40"
                />
                <div>
                    <h3 class="font-bold tracking-wide text-base sm:text-lg text-orange-400">{{ odabranaPizza.naziv }}</h3>
                </div>
            </div>

            <!-- Odabir veličine -->
            <div class="flex items-center justify-center sm:justify-start flex-wrap gap-2 w-full sm:w-auto">
                <button
                    v-for="(cijena, velicina) in odabranaPizza.cijene"
                    :key="velicina"
                    @click="odabranaVelicina = velicina"
                    :class="[
                        'px-3 py-1 rounded-lg border border-slate-500 text-sm sm:text-base hover:bg-orange-500 hover:text-white transition-all cursor-pointer',
                        odabranaVelicina === velicina ? 'bg-orange-500 text-white' : 'bg-slate-600/40 text-white',
                    ]"
                >
                    {{ velicina }} – {{ cijena }}€
                </button>
            </div>

            <!-- Odabir količine -->
            <div class="flex items-center justify-center space-x-2 w-full sm:w-auto">
                <button @click="kolicina > 1 ? kolicina-- : (kolicina = 1)" class="w-8 h-8 flex items-center justify-center rounded-full bg-orange-500 text-white font-bold hover:bg-orange-600 transition-all cursor-pointer">-</button>
                <div class="px-3 py-1 bg-slate-600/40 backdrop-blur-sm rounded-md border border-slate-500 text-sm sm:text-base">{{ kolicina }}</div>
                <button @click="kolicina++" class="w-8 h-8 flex items-center justify-center rounded-full bg-orange-500 text-white font-bold hover:bg-orange-600 transition-all cursor-pointer">+</button>
            </div>

            <!-- Ukupno za odabranu stavku -->
            <div class="w-full sm:w-auto text-center font-semibold text-lg text-orange-400 tracking-wide">
                Stavka: {{ ukupna_cijena_stavke || '0.00' }}€
            </div>

            <!-- Dodaj u košaricu -->
            <button
                @click="dodajUNarudzbu"
                class="bg-orange-500 text-white font-semibold px-4 py-2 rounded-xl shadow-md shadow-black/40 hover:bg-orange-600 transition-all tracking-wide cursor-pointer w-full sm:w-auto text-center"
            >
                Dodaj u košaricu
            </button>

            <!-- Naruči -->
            <button
                @click="posaljiNarudzbu"
                class="bg-orange-500 text-white font-semibold px-4 py-2 rounded-xl shadow-md shadow-black/40 hover:bg-orange-600 transition-all tracking-wide cursor-pointer w-full sm:w-auto text-center"
            >
                Naruči
            </button>
        </div>

        <!-- Podaci za dostavu -->
        <div class="mt-4 max-w-4xl mx-auto grid grid-cols-1 sm:grid-cols-3 gap-3">
            <input
                v-model="prezime"
                type="text"
                placeholder="Prezime"
                class="px-3 py-2 rounded-lg bg-slate-800/70 border border-slate-500 text-white placeholder-slate-400 text-sm focus:outline-none focus:border-orange-400"
            />
            <input
                v-model="adresa"
                type="text"
                placeholder="Adresa dostave"
                class="px-3 py-2 rounded-lg bg-slate-800/70 border border-slate-500 text-white placeholder-slate-400 text-sm focus:outline-none focus:border-orange-400"
            />
            <input
                v-model="telefon"
                type="text"
                placeholder="Broj telefona"
                class="px-3 py-2 rounded-lg bg-slate-800/70 border border-slate-500 text-white placeholder-slate-400 text-sm focus:outline-none focus:border-orange-400"
            />
        </div>

        <!-- Prikaz statusa narudžbe -->
        <div
            v-if="statusPoruka"
            :class="[
                'mt-3 max-w-4xl mx-auto px-4 py-2 rounded-lg text-sm font-medium text-center border',
                jeGreska
                    ? 'bg-red-500/20 border-red-400 text-red-200'
                    : 'bg-emerald-500/20 border-emerald-400 text-emerald-200'
            ]"
        >
            {{ statusPoruka }}
        </div>

        <!-- Prikaz stavki u košarici -->
        <div v-if="narucene_pizze.length" class="mt-4 max-w-2xl mx-auto max-h-40 overflow-y-auto bg-slate-800/50 backdrop-blur-sm rounded-lg p-3 border border-slate-600">
            <div class="flex items-center justify-between mb-2">
                <h4 class="font-semibold text-lg text-white">Stavke u košarici:</h4>
                <span class="text-sm font-bold text-orange-400">Ukupno košarica: {{ ukupnaCijenaKosarice }}€</span>
            </div>
            <ul class="space-y-2">
                <li v-for="(stavka, index) in narucene_pizze" :key="`${stavka.naziv}-${stavka.velicina}`" class="flex items-center justify-between bg-slate-700/50 rounded-md p-2">
                    <div class="text-white">{{ stavka.naziv }} ({{ stavka.velicina }}) x{{ stavka.kolicina }}</div>
                    <div class="flex items-center space-x-3">
                        <span class="text-orange-400 font-semibold">{{ (stavka.cijena * stavka.kolicina).toFixed(2) }}€</span>
                        <button
                            @click="ukloniStavku(index)"
                            class="px-2 py-0.5 rounded bg-red-500/80 hover:bg-red-600 text-white text-xs font-semibold transition-all cursor-pointer"
                            title="Ukloni stavku"
                        >
                            Ukloni
                        </button>
                    </div>
                </li>
            </ul>
        </div>
    </footer>
</template>

<script setup>
import { ref, computed, watch } from 'vue';
import axios from 'axios';

const props = defineProps({
    odabranaPizza: {
        type: Object,
        required: true
    }
});

const emit = defineEmits(['close']);

const fallbackSlika = 'https://images.unsplash.com/photo-1574071318508-1cdbab80d002?auto=format&fit=crop&w=800&q=80';
function zamijeniSliku(event) {
    event.target.src = fallbackSlika;
}

const narucene_pizze = ref([]);
const odabranaVelicina = ref('mala');
const kolicina = ref(1);

const prezime = ref('');
const adresa = ref('');
const telefon = ref('');

const statusPoruka = ref('');
const jeGreska = ref(false);

function prikaziStatus(poruka, greska = false) {
    statusPoruka.value = poruka;
    jeGreska.value = greska;
}

watch(() => props.odabranaPizza, () => {
    odabranaVelicina.value = 'mala';
    kolicina.value = 1;
    statusPoruka.value = '';
});

const ukupna_cijena_stavke = computed(() => {
    const cijenaPoKomadu = props.odabranaPizza.cijene[odabranaVelicina.value];
    return (cijenaPoKomadu * kolicina.value).toFixed(2);
});

const ukupnaCijenaKosarice = computed(() => {
    return narucene_pizze.value
        .reduce((suma, stavka) => suma + stavka.cijena * stavka.kolicina, 0)
        .toFixed(2);
});

function dodajUNarudzbu() {
    const postojecaStavka = narucene_pizze.value.find(
        (stavka) => stavka.naziv === props.odabranaPizza.naziv && stavka.velicina === odabranaVelicina.value
    );

    if (postojecaStavka) {
        postojecaStavka.kolicina += kolicina.value;
    } else {
        narucene_pizze.value.push({
            naziv: props.odabranaPizza.naziv,
            velicina: odabranaVelicina.value,
            kolicina: kolicina.value,
            cijena: props.odabranaPizza.cijene[odabranaVelicina.value]
        });
    }

    odabranaVelicina.value = 'mala';
    kolicina.value = 1;
    statusPoruka.value = '';
}

function ukloniStavku(index) {
    narucene_pizze.value.splice(index, 1);
}

async function posaljiNarudzbu() {
    try {
        if (narucene_pizze.value.length === 0) {
            prikaziStatus('Košarica je prazna! Molimo dodajte pizze prije narudžbe.', true);
            return;
        }

        const p = prezime.value.trim();
        const a = adresa.value.trim();
        const t = telefon.value.trim();

        const prezimeRegex = /^[A-Za-zČčĆćŽžŠšĐđ\s-]{2,}$/;
        const adresaRegex = /^(?=.*[A-Za-zČčĆćŽžŠšĐđ])(?=.*\d)[A-Za-zČčĆćŽžŠšĐđ0-9\s.,/-]{5,}$/;
        const telefonRegex = /^\d{6,15}$/;

        const praznaPolja = [];
        const neispravnaPolja = [];

        if (!p) praznaPolja.push('prezime');
        else if (!prezimeRegex.test(p)) neispravnaPolja.push('ispravno prezime');

        if (!a) praznaPolja.push('adresu');
        else if (!adresaRegex.test(a)) neispravnaPolja.push('ispravnu adresu');

        if (!t) praznaPolja.push('broj telefona');
        else if (!telefonRegex.test(t)) neispravnaPolja.push('ispravan broj telefona');

        if (praznaPolja.length === 3) {
            prikaziStatus('Niste unijeli nikakve podatke za dostavu.', true);
            return;
        }

        if (neispravnaPolja.length > 0 && praznaPolja.length > 0) {
            prikaziStatus(
                `Unesite ${neispravnaPolja.join(' i ')} te dopunite ${praznaPolja.join(' i ')}.`,
                true
            );
            return;
        }

        if (praznaPolja.length > 0) {
            prikaziStatus(`Unesite ${praznaPolja.join(' i ')}.`, true);
            return;
        }

        if (neispravnaPolja.length > 0) {
            prikaziStatus(`Unesite ${neispravnaPolja.join(' i ')}.`, true);
            return;
        }

        const podaciZaDostavu = {
            prezime: p,
            adresa: a,
            telefon: t
        };

        const odgovor = await axios.post('http://localhost:3000/narudzbe', {
            narucene_pizze: narucene_pizze.value,
            podaci_dostava: podaciZaDostavu
        });

        console.log('Narudžba uspješno poslana:', odgovor.data);
        prikaziStatus('Hvala! Vaša narudžba je uspješno poslana.', false);

        narucene_pizze.value = [];
        prezime.value = '';
        adresa.value = '';
        telefon.value = '';
    } catch (error) {
        console.error('Greška pri slanju narudžbe:', error);
        prikaziStatus('Došlo je do greške pri slanju narudžbe. Molimo pokušajte ponovno.', true);
    }
}
</script>