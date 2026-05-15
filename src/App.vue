<template>
  <div class="app">
    <div class="card">
      <h3> Random Quote Generator</h3>

      <p v-if="quote" class="quote">“{{ quote.quote }}”</p>

      <p v-if="quote" class="author"> — {{ quote.author }}</p>

      <div class="buttons">
        <button class="btn copy" @click="copy">Copy</button>
        <button class="btn new" @click="getQuote">New Quote</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      quotes: [],
      quote: null
    };
  },

  mounted() {
    this.getQuote();
  },

  methods: {
    async getQuote() {
      const res = await fetch("https://dummyjson.com/quotes");
      const data = await res.json();

      this.quotes = data.quotes;

      this.quote = this.quotes[Math.floor(Math.random() * this.quotes.length)];
    },

    copy() {
      if (!this.quote) return;

      const text = `"${this.quote.quote}" - ${this.quote.author}`;

      navigator.clipboard.writeText(text);
      alert("Copied!");
    }
  }
};
</script>

<style>
body {
  margin: 0;
  font-family: "Segoe UI", sans-serif;
  background: linear-gradient(135deg, #0f172a, #1e3a8a, #2563eb);
  background-repeat: no-repeat;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.card {
  width: 420px;
  padding: 30px;
  border-radius: 25px;

  background: rgba(15, 23, 42, 0.35);

  border: 1px solid rgba(255,255,255,0.15);

  box-shadow: 0 8px 30px rgba(0,0,0,0.45);

  text-align: center;
}


h3 {
  color: #93c5fd;
  font-size: 20px;
}

.quote {
  color: #f1f5f9;
  font-size: 18px;
  line-height: 1.7;
}

.author {
  color: #cbd5e1;
  margin-top: 15px;
  font-style: italic;
}

button {
  padding: 12px 18px;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  font-size: 15px;
  transition: 0.3s ease;
}

.copy {
  background: #1e40af;
  color: white;
  margin: 10px;
}

.copy:hover {
  background: #2563eb;
  transform: scale(1.05);
}

.new {
  background: linear-gradient(135deg, #2563eb, #60a5fa);
  color: white;
}

.new:hover {
  transform: scale(1.05);
  opacity: 0.9;
}
</style>