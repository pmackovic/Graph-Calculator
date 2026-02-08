<template>
  <div class="glavni-omot">
    <div class="okvir">
      <h1>Kalkulator Grafova</h1>

      <div class="gore-desno">
        <label class="switch">
          <input type="checkbox" v-model="smer" />
          <span class="tekst-switch">{{
            smer ? "Usmeren (->)" : "Neusmeren (--)"
          }}</span>
        </label>
      </div>

      <div class="graf-okvir">
        <div ref="grafRef" class="prozor-za-graf"></div>
      </div>

      <div class="glavni-raspored">
        <div class="kolona">
          <div class="kutija">
            <h3>1. Dodaj Cvorove</h3>
            <div class="red">
              <input
                v-model="unosCvora"
                placeholder="Ime cvora"
                @keyup.enter="ubaciCvor"
              />
              <button @click="ubaciCvor">Dodaj</button>
            </div>
            <div class="lista-tagova">
              <span v-for="c in mojiCvorovi" :key="c" class="tag">
                {{ c }} <button class="iks" @click="brisiCvor(c)">x</button>
              </span>
            </div>
          </div>

          <div class="kutija">
            <h3>2. Dodaj Veze</h3>
            <div class="red">
              <select v-model="novaVeza.od">
                <option disabled value="">Od</option>
                <option v-for="c in mojiCvorovi" :value="c">{{ c }}</option>
              </select>
              <span>{{ smer ? "->" : "--" }}</span>
              <select v-model="novaVeza.do">
                <option disabled value="">Do</option>
                <option v-for="c in mojiCvorovi" :value="c">{{ c }}</option>
              </select>
              <input
                type="number"
                v-model="novaVeza.tezina"
                min="1"
                placeholder="Tezina"
                class="malo-polje"
              />
              <button @click="ubaciVezu">Dodaj</button>
            </div>
            <ul>
              <li v-for="(v, i) in mojeVeze" :key="i">
                {{ v.od }} {{ smer ? "->" : "--" }} {{ v.do }} ({{ v.tezina }})
                <button class="brisi-txt" @click="brisiVezu(i)">Obrisi</button>
              </li>
            </ul>
          </div>
        </div>

        <div class="kolona">
          <div class="kutija siva">
            <h3>3. Izracunaj</h3>

            <div class="deo">
              <h4>Najkraci put</h4>
              <div class="red">
                <select v-model="start">
                  <option disabled value="">Pocetak</option>
                  <option v-for="c in mojiCvorovi" :value="c">{{ c }}</option>
                </select>
                <select v-model="kraj">
                  <option disabled value="">Kraj</option>
                  <option v-for="c in mojiCvorovi" :value="c">{{ c }}</option>
                </select>
                <button class="zeleno" @click="radiDajkstru">Nadji Put</button>
              </div>
            </div>

            <hr />

            <div class="deo">
              <h4>Minimalno stablo</h4>
              <button class="zeleno" @click="radiKruskala">Nadji Stablo</button>
            </div>
          </div>

          <div v-if="greska" class="rezultat crveno">{{ greska }}</div>

          <div v-if="rezultatPut" class="rezultat zeleno-bg">
            <h3>Rezultat Puta</h3>
            <p>Put: {{ rezultatPut.putanja.join(" -> ") }}</p>
            <p>Ukupno: {{ rezultatPut.ukupno }}</p>
          </div>

          <div v-if="rezultatStablo" class="rezultat plavo-bg">
            <h3>Rezultat Stabla</h3>
            <p>Ukupna tezina: {{ rezultatStablo.ukupno }}</p>
            <ul>
              <li v-for="g in rezultatStablo.grane" :key="g.od + g.do">
                {{ g.od }} -- {{ g.do }} ({{ g.tezina }})
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, watch, onMounted } from "vue";
import { Network } from "vis-network/standalone";

const mojiCvorovi = ref([]);
const mojeVeze = ref([]);
const smer = ref(true);

const unosCvora = ref("");
const novaVeza = reactive({ od: "", do: "", tezina: 1 });
const start = ref("");
const kraj = ref("");

const rezultatPut = ref(null);
const rezultatStablo = ref(null);
const greska = ref("");

const grafRef = ref(null);
let mreza = null;

const ubaciCvor = () => {
  const val = unosCvora.value.trim();
  if (val && !mojiCvorovi.value.includes(val)) {
    mojiCvorovi.value.push(val);
    unosCvora.value = "";
    ocisti();
  }
};

const ubaciVezu = () => {
  if (novaVeza.od && novaVeza.do && novaVeza.tezina > 0) {
    mojeVeze.value.push({ ...novaVeza });
    novaVeza.od = "";
    novaVeza.do = "";
    novaVeza.tezina = 1;
    ocisti();
  }
};

const brisiCvor = (ime) => {
  mojiCvorovi.value = mojiCvorovi.value.filter((x) => x !== ime);
  mojeVeze.value = mojeVeze.value.filter((x) => x.od !== ime && x.do !== ime);
  ocisti();
};

const brisiVezu = (idx) => {
  mojeVeze.value.splice(idx, 1);
  ocisti();
};

const ocisti = () => {
  rezultatPut.value = null;
  rezultatStablo.value = null;
  greska.value = "";
  crtajGraf();
};

const radiDajkstru = async () => {
  ocisti();
  try {
    const odg = await fetch("http://localhost:5049/dajkstra", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        cvorovi: mojiCvorovi.value,
        veze: mojeVeze.value,
        pocetak: start.value,
        kraj: kraj.value,
        imaSmer: smer.value,
      }),
    });
    const podaci = await odg.json();
    if (podaci.poruka) greska.value = podaci.poruka;
    else {
      rezultatPut.value = podaci;
      setTimeout(crtajGraf, 100);
    }
  } catch (e) {
    greska.value = "Ne radi server";
  }
};

const radiKruskala = async () => {
  ocisti();
  smer.value = false;
  try {
    const odg = await fetch("http://localhost:5049/kruskal", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        cvorovi: mojiCvorovi.value,
        veze: mojeVeze.value,
        pocetak: "",
        kraj: "",
        imaSmer: false,
      }),
    });
    const podaci = await odg.json();
    if (podaci.poruka) greska.value = podaci.poruka;
    else {
      rezultatStablo.value = podaci;
      setTimeout(crtajGraf, 100);
    }
  } catch (e) {
    greska.value = "Ne radi server";
  }
};

const crtajGraf = () => {
  if (!grafRef.value) return;

  // Priprema podataka za VIS-NETWORK
  const cvoroviVis = mojiCvorovi.value.map((c) => {
    let boja = "#D2E5FF";

    if (rezultatPut.value && rezultatPut.value.putanja) {
      if (rezultatPut.value.putanja.includes(c)) boja = "#ff9999";
    }

    return { id: c, label: c, color: boja };
  });

  const vezeVis = mojeVeze.value.map((v, index) => {
    let boja = "#848484";
    let debljina = 1;

    // Bojenje Dajkstre
    if (rezultatPut.value && rezultatPut.value.putanja) {
      const put = rezultatPut.value.putanja;
      for (let i = 0; i < put.length - 1; i++) {
        if (
          (put[i] === v.od && put[i + 1] === v.do) ||
          (!smer.value && put[i] === v.do && put[i + 1] === v.od)
        ) {
          boja = "red";
          debljina = 3;
        }
      }
    }

    // Bojenje Kruskala
    if (rezultatStablo.value && rezultatStablo.value.grane) {
      const grane = rezultatStablo.value.grane;
      const nadjena = grane.find(
        (g) =>
          (g.od === v.od && g.do === v.do) || (g.od === v.do && g.do === v.od),
      );
      if (nadjena) {
        boja = "#00cc00";
        debljina = 3;
      }
    }

    return {
      from: v.od,
      to: v.do,
      label: v.tezina.toString(),
      arrows: smer.value ? "to" : "",
      color: { color: boja },
      width: debljina,
    };
  });

  const podaci = { nodes: cvoroviVis, edges: vezeVis };
  const opcije = {
    physics: { enabled: true },
    edges: { font: { align: "top" } },
    height: "100%",
    width: "100%",
  };

  mreza = new Network(grafRef.value, podaci, opcije);
};

watch(
  [mojiCvorovi, mojeVeze, smer],
  () => {
    crtajGraf();
  },
  { deep: true },
);

onMounted(() => {
  crtajGraf();
});
</script>

<style scoped>
/* OVO CENTRIRA SVE NA EKRANU */
.glavni-omot {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #eef2f5; /* Siva pozadina celog sajta */
  padding: 20px;
  box-sizing: border-box;
}

.okvir {
  width: 900px; /* Fiksna sirina da bude lepo */
  font-family: sans-serif;
  background: white; /* Bela kartica */
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1); /* Senka da iskoci */
}

.graf-okvir {
  width: 100%;
  height: 300px;
  border: 2px solid #ddd;
  border-radius: 8px;
  margin-bottom: 20px;
  background: #fafafa;
}
.prozor-za-graf {
  width: 100%;
  height: 100%;
}

.glavni-raspored {
  display: flex;
  gap: 20px;
}
.kolona {
  flex: 1;
}

.kutija {
  margin-bottom: 20px;
  padding: 15px;
  border: 1px solid #ccc;
  border-radius: 8px;
}
.siva {
  background: #f5f5f5;
}
.gore-desno {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 10px;
}
.red {
  display: flex;
  gap: 10px;
  align-items: center;
  margin-bottom: 5px;
}
input,
select {
  padding: 5px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
.malo-polje {
  width: 60px;
}
button {
  padding: 6px 12px;
  cursor: pointer;
  border-radius: 4px;
  border: 1px solid #999;
}

.zeleno {
  background: #42b883;
  color: white;
  border: none;
  font-weight: bold;
}
.zeleno:hover {
  opacity: 0.9;
}

.lista-tagova {
  display: flex;
  gap: 6px;
  margin-top: 10px;
  flex-wrap: wrap;
}

.tag {
  background: white;
  color: #333;
  padding: 3px 8px;
  border-radius: 15px;
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 13px;
  border: 1px solid #ccc;
}

.iks {
  background: #ff5252;
  color: white;
  border: none;
  border-radius: 50%;
  width: 16px;
  height: 16px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 10px;
  padding: 0;
}

ul {
  list-style: none;
  padding: 0;
}
li {
  background: #fafafa;
  margin: 5px 0;
  padding: 8px;
  border: 1px solid #ddd;
  display: flex;
  justify-content: space-between;
  border-radius: 4px;
}
.brisi-txt {
  color: red;
  background: none;
  border: 1px solid #ffcccc;
  font-size: 12px;
  border-radius: 4px;
}
.brisi-txt:hover {
  background: #ffe6e6;
}

.rezultat {
  padding: 15px;
  margin-top: 15px;
  border-radius: 8px;
}
.crveno {
  background: #ffe6e6;
  color: red;
  border: 1px solid red;
}
.zeleno-bg {
  background: #e6fffa;
  border: 1px solid #42b883;
  color: #004d40;
}
.plavo-bg {
  background: #e3f2fd;
  border: 1px solid #2196f3;
  color: #0d47a1;
}
</style>
