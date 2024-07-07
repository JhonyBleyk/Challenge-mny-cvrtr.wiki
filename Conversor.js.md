// conversor.js mejorado con ia

const API_KEY = "75ada4e47ac3a3871d91e185";
const API_URL = `https://v6.exchangerate-api.com/v6/${API_KEY}/latest/`;

// Obtener las tasas de cambio desde la API
async function getExchangeRates(baseCurrency) {
    try {
        const response = await fetch(`${API_URL}${baseCurrency}`);
        if (!response.ok) {
            throw new Error('Error al obtener las tasas de cambio.');
        }
        const data = await response.json();
        return data.conversion_rates;
    } catch (error) {
        console.error(error);
        alert('No se pudieron obtener las tasas de cambio. Inténtalo de nuevo más tarde.');
    }
}

async function convertCurrency() {
    const amount = document.getElementById("amount").value;
    const fromCurrency = document.getElementById("fromCurrency").value;
    const toCurrency = document.getElementById("toCurrency").value;

    if (amount === "" || isNaN(amount)) {
        alert("Por favor, ingresa una cantidad válida.");
        return;
    }

    const rates = await getExchangeRates(fromCurrency);
    if (!rates) return;

    const rate = rates[toCurrency];
    const convertedAmount = amount * rate;

    document.getElementById("result").innerText = `${amount} ${fromCurrency} = ${convertedAmount.toFixed(2)} ${toCurrency}`;
}