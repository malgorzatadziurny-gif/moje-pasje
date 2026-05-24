// LICZNIK ODWIEDZIN
function updateCounter() {
    let visits = localStorage.getItem('page_visits');
    if (visits) {
        visits = parseInt(visits) + 1;
    } else {
        visits = 1;
    }
    localStorage.setItem('page_visits', visits);
    document.getElementById('visit-counter').innerText = visits;
}
updateCounter();

// TRYB CIEMNY (DARK MODE)
const toggleButton = document.getElementById('theme-toggle');
const savedTheme = localStorage.getItem('theme');

if (savedTheme === 'dark') {
    document.documentElement.setAttribute('data-theme', 'dark');
}

toggleButton.addEventListener('click', () => {
    const currentTheme = document.documentElement.getAttribute('data-theme');
    if (currentTheme === 'dark') {
        document.documentElement.removeAttribute('data-theme');
        localStorage.setItem('theme', 'light');
    } else {
        document.documentElement.setAttribute('data-theme', 'dark');
        localStorage.setItem('theme', 'dark');
    }
});