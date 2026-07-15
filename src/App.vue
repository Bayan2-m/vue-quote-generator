<template>
  <div class="app">
    <div class="card" :class="selectedMood.toLowerCase()">

      <h3>✨ Random Quote Generator</h3>

      <section class="mood-selection">
        <label for="mood">😊 Choose Your Mood</label>

        <select id="mood" v-model="selectedMood">
          <option value="All">🌍 All</option>
          <option value="Motivation">💪 Motivation</option>
          <option value="Happiness">😊 Happiness</option>
          <option value="Hope">🌱 Hope</option>
          <option value="Peace">🕊️ Peace</option>
          <option value="Love">❤️ Love</option>
        </select>
      </section>

      <p v-if="quote" class="quote">
        {{ showArabic ? quote.arabic : quote.text }}
      </p>

      <p v-if="quote" class="author">
        — {{ quote.author }}
      </p>

      <div class="buttons">
        <button class="btn copy" @click="copy">📋 Copy</button>
        <button class="btn translate" @click="translate">🌍 Translate</button>
        <button class="btn share" @click="share">📤 Share</button>
        <button class="btn new" @click="getQuote">🎲 New Quote</button>
      </div>

    </div>
  </div>
</template>



<script>
import { quotes } from "./data/quotes";

export default {
  data() {
    return {
      quotes,
      quote: null,
      selectedMood: "All",
      showArabic: false,
    };
  },

  mounted() {
    this.getQuote();
  },

  methods: {
    getQuote() {
      let filteredQuotes;

      if (this.selectedMood === "All") {
        filteredQuotes = this.quotes;
      } else {
        filteredQuotes = this.quotes.filter(
          (quote) => quote.mood === this.selectedMood
        );
      }

      const randomIndex = Math.floor(
        Math.random() * filteredQuotes.length
      );

      this.quote = filteredQuotes[randomIndex];
      this.showArabic = false;
    },

    copy() {
      if (!this.quote) return;

      const textToCopy = this.showArabic
        ? `“${this.quote.arabic}” — ${this.quote.author}`
        : `“${this.quote.text}” — ${this.quote.author}`;

      navigator.clipboard.writeText(textToCopy);
      alert("Quote copied!");
    },

    translate() {
      if (!this.quote) return;

      this.showArabic = !this.showArabic;
    },

    share() {
      if (!this.quote) return;

      const textToShare = this.showArabic
        ? `“${this.quote.arabic}” — ${this.quote.author}`
        : `“${this.quote.text}” — ${this.quote.author}`;

      if (navigator.share) {
        navigator.share({
          title: "Random Quote",
          text: textToShare,
        });
      } else {
        navigator.clipboard.writeText(textToShare);
        alert("Sharing is not supported. Quote copied instead!");
      }
    },
  },
};
</script>




<style>
body {
  margin: 0;
  min-height: 100vh;
  font-family: "Segoe UI", sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #0f172a, #1e3a8a, #2563eb);
}

.app {
  width: 100%;
  min-height: 100vh;

  display: flex;
  justify-content: center;
  align-items: center;
}
.mood-selection {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 15px;
  margin: 30px 0;
  flex-wrap: wrap;
}

.mood-selection label {
  font-size: 18px;
  font-weight: 600;
  color: #f8fafc;
}

.mood-selection select {
  width: 220px;
  padding: 12px 15px;

  color: #fff;
  background: rgba(255, 255, 255, 0.12);

  border: 1px solid rgba(255, 255, 255, 0.25);
  border-radius: 12px;

  backdrop-filter: blur(10px);

  outline: none;
  cursor: pointer;
  transition: .3s;
}

.mood-selection select:hover {
  background: rgba(255,255,255,.18);
  transform: translateY(-2px);
}

.mood-selection select:focus {
  border-color: #60a5fa;
  box-shadow: 0 0 10px rgba(96,165,250,.4);
}

.mood-selection option {
  background: #1e3a8a;
  color: white;
}
.card {
  width: 560px;
  padding: 40px;
  border-radius: 25px;
  text-align: center;
  color: white;

  background: rgba(255,255,255,.08);
  backdrop-filter: blur(15px);

  border: 1px solid rgba(255,255,255,.15);

  box-shadow: 0 15px 35px rgba(0,0,0,.35);

  transition: .4s;
}

.card:hover {
  transform: translateY(-5px);
}

h3 {
  margin-bottom: 25px;
  font-size: 26px;
}

.quote{
    font-size:26px;

    line-height:1.8;

    min-height:140px;

    margin:40px 0;

    font-weight:500;
}
.author{
    margin-bottom:35px;

    color:#e5e7eb;

    font-size:20px;

    font-style:italic;
}

.buttons {
  margin-top: 30px;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}

.btn {
  padding: 12px;
  border: none;
  border-radius: 12px;
  color: white;
  cursor: pointer;
  font-size: 15px;
  font-weight: bold;
  transition: .3s;
}

.btn:hover {
  transform: scale(1.05);
}

.copy {
  background: #2563eb;
}

.translate {
  background: #7c3aed;
}

.share {
  background: #0891b2;
}

.new {
  background: #16a34a;
}

/* Mood Colors */

.card.all {
  border-left: 6px solid #60a5fa;
}

.card.motivation {
  border-left: 6px solid #f97316;
}

.card.happiness {
  border-left: 6px solid #facc15;
}

.card.hope {
  border-left: 6px solid #22c55e;
}

.card.peace {
  border-left: 6px solid #38bdf8;
}

.card.love {
  border-left: 6px solid #ec4899;
}

/* ================= Responsive ================= */

@media (max-width: 768px) {

  .card {
    width: 90%;
    padding: 30px 20px;
  }

  h3 {
    font-size: 24px;
  }

  .quote {
    font-size: 22px;
    min-height: auto;
  }

  .author {
    font-size: 18px;
  }

  .buttons {
    grid-template-columns: 1fr;
  }

  .btn {
    width: 100%;
  }

  .mood-selection {
    flex-direction: column;
    gap: 12px;
  }

  .mood-selection select {
    width: 100%;
  }
}

@media (max-width: 480px) {

  .card {
    width: 95%;
    padding: 20px 15px;
    border-radius: 18px;
  }

  h3 {
    font-size: 20px;
  }

  .quote {
    font-size: 18px;
    line-height: 1.7;
  }

  .author {
    font-size: 16px;
  }

  .mood-selection label {
    font-size: 16px;
  }

  .mood-selection select {
    font-size: 15px;
    padding: 10px;
  }

  .btn {
    padding: 11px;
    font-size: 14px;
  }
}
</style>