<!DOCTYPE html>
<html lang="sk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interaktívny Maratónsky Plán s Dátumami a Splnenými Úlohami</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Calm Endurance -->
    <!-- Application Structure Plan: Aplikácia je navrhnutá ako interaktívny dashboard s jedinou stránkou, ktorá teraz obsahuje aj možnosť sledovania plnenia úloh a súhrnný prehľad. Týždenný prehľad je vo forme kariet, čo je vizuálne príťažlivejšie a responzívnejšie. Kľúčovým prvkom je graf znázorňujúci progresiu dlhých behov. Navigácia medzi týždňami umožňuje sledovať celý tréningový cyklus. Pridané konkrétne dátumy ku každému dňu a týždňu zvyšujú praktickú použiteľnosť. Sekcia súhrnu poskytuje okamžitú spätnú väzbu o celkovom progrese. Táto štruktúra bola zvolená, pretože transformuje pasívne informácie na aktívny a motivujúci nástroj, ktorý pomáha lepšie pochopiť, sledovať a spravovať tréningovú záťaž a zvyšuje motiváciu prostredníctvom vizuálneho pokroku. -->
    <!-- Visualization & Content Choices: 
        - Report Info: Týždenný rozpis s dátumami a splnenými úlohami -> Goal: Organizovať/Informovať s časovým kontextom a sledovaním pokroku -> Viz: Interaktívne denné karty v mriežke s dátumami a zaškrtávacím políčkom -> Interaction: Výber týždňa aktualizuje obsah a dátumy; zaškrtnutie aktualizuje stav a súhrn -> Justification: Zlepšuje sledovanie plánu, pomáha s organizáciou času a motivuje.
        - Report Info: Progresia dlhého behu -> Goal: Zobraziť zmenu v čase -> Viz: Čiarový graf (Chart.js) -> Interaction: Statický prehľad všetkých týždňov pre kontext -> Justification: Jasne vizualizuje najdôležitejší prvok tréningu.
        - Report Info: Kľúčové metriky (celkový objem, najdlhší beh) -> Goal: Informovať/Sumarizovať -> Viz: Dynamické textové polia -> Interaction: Aktualizujú sa pri zmene týždňa -> Justification: Poskytuje rýchly prehľad o týždennej záťaži.
        - Report Info: Súhrn aktivít -> Goal: Poskytnúť celkový prehľad progresu -> Viz: Dynamický zoznam typov aktivít s počtami plánovaných/dokončených -> Interaction: Aktualizuje sa pri označení aktivity ako splnenej -> Justification: Umožňuje používateľovi vidieť celkový obraz jeho tréningového úsilia a povzbudzuje ho.
        - Report Info: Tipy a poznámky -> Goal: Informovať -> Viz: Štruktúrovaný text v modálnych oknách alebo kartách -> Interaction: Kliknutie na zobrazenie detailov -> Justification: Zoskupuje dôležité rady pre ľahký prístup bez zahltenia hlavného pohľadu.
    -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8f7f4;
            color: #3d3d3d;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 400px;
            }
        }
        .nav-button {
            transition: all 0.3s ease;
        }
        .nav-button.active {
            background-color: #3b82f6;
            color: white;
            font-weight: 700;
        }
        .card-icon {
            font-size: 1.75rem;
            line-height: 1;
        }
        .day-date {
            font-size: 0.875rem; /* text-sm */
            color: #6b7280; /* text-gray-500 */
        }
        .card-completed {
            background-color: #e6ffe6; /* Light green background for completed tasks */
            opacity: 0.8;
        }
        .checkbox-container {
            display: flex;
            align-items: center;
            justify-content: flex-end;
            margin-top: 1rem;
        }
        .checkbox-container input[type="checkbox"] {
            margin-left: 0.5rem;
            width: 1.25rem;
            height: 1.25rem;
            cursor: pointer;
        }
    </style>
</head>
<body class="antialiased">
    <div class="container mx-auto p-4 sm:p-6 lg:p-8">
        <header class="text-center mb-8">
            <h1 class="text-4xl md:text-5xl font-bold text-blue-600 mb-2">Príprava na Lisabonský Maratón</h1>
            <p class="text-lg text-gray-600">Váš interaktívny tréningový plán na 8 týždňov</p>
            <div id="countdown" class="mt-4 text-2xl font-semibold bg-white p-3 rounded-xl shadow-sm inline-block"></div>
        </header>

        <main>
            <section id="navigation" class="mb-6">
                <h2 class="text-xl font-bold text-center mb-4">Vyberte si týždeň</h2>
                <div id="week-nav-container" class="flex flex-wrap justify-center gap-2">
                </div>
            </section>
            
            <section id="metrics" class="mb-8 p-6 bg-white rounded-xl shadow-md">
                 <h3 class="text-2xl font-bold text-center mb-4" id="metrics-title">Prehľad Týždňa</h3>
                 <div class="grid grid-cols-1 md:grid-cols-3 gap-4 text-center">
                    <div>
                        <p class="text-gray-500">Plánovaný bežecký objem</p>
                        <p id="total-km" class="text-3xl font-bold text-blue-600"></p>
                    </div>
                    <div>
                        <p class="text-gray-500">Najdlhší beh</p>
                        <p id="long-run-km" class="text-3xl font-bold text-green-600"></p>
                    </div>
                    <div>
                        <p class="text-gray-500">Kľúčový tréning</p>
                        <p id="key-workout" class="text-3xl font-bold text-yellow-600"></p>
                    </div>
                 </div>
            </section>

            <section id="weekly-plan">
                <div id="plan-container" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-7 gap-4">
                </div>
            </section>

            <section id="summary" class="mt-12 p-6 bg-white rounded-xl shadow-md">
                <h2 class="text-2xl font-bold text-center mb-4">Súhrn Tréningových Aktivít</h2>
                <p class="text-center text-gray-600 mb-6">Tu nájdete prehľad vašich naplánovaných a dokončených tréningov počas celého cyklu.</p>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-center" id="summary-content">
                    <!-- Summary items will be rendered here by JS -->
                </div>
            </section>
            
            <section id="progression-chart" class="mt-12 p-6 bg-white rounded-xl shadow-md">
                <h2 class="text-2xl font-bold text-center mb-4">Progresia Dlhých Behov (Long Run)</h2>
                <p class="text-center text-gray-600 mb-6">Vizualizácia postupného navyšovania vzdialenosti je kľúčom k úspešnej adaptácii tela na maratónsku záťaž. Sledujte, ako sa vaša vytrvalosť systematicky buduje týždeň po týždni.</p>
                <div class="chart-container">
                    <canvas id="longRunChart"></canvas>
                </div>
            </section>

            <section id="tips" class="mt-12">
                <h2 class="text-2xl font-bold text-center mb-4">Dôležité Tipy od Trénera</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                    <div class="bg-white p-6 rounded-lg shadow-sm">
                        <h3 class="font-bold text-lg mb-2">🎧 Počúvajte svoje telo</h3>
                        <p class="text-gray-600">Ak sa cítite preťažení, nebojte sa vymeniť tréning za deň voľna. Pretrénovanie je horšie ako mierny oddych.</p>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm">
                        <h3 class="font-bold text-lg mb-2">🍎 Výživa a Hydratácia</h3>
                        <p class="text-gray-600">Testujte gély, tyčinky a nápoje počas dlhých behov. Na maratóne už neexperimentujte s ničím novým.</p>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm">
                        <h3 class="font-bold text-lg mb-2">🧘 Strečing a Mobilita</h3>
                        <p class="text-gray-600">Pridajte dostatočný strečing a valcovanie (foam rolling), aby ste podporili regeneráciu a predišli zraneniam.</p>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm">
                        <h3 class="font-bold text-lg mb-2">🌙 Kvalitný Spánok</h3>
                        <p class="text-gray-600">Intenzívny tréning si vyžaduje dostatok spánku pre obnovu síl. Je to rovnako dôležité ako samotný beh.</p>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const marathonDate = new Date('2025-10-27T09:00:00'); // Monday, Oct 27, 2025
            const eightWeeksBeforeMarathon = new Date(marathonDate);
            eightWeeksBeforeMarathon.setDate(marathonDate.getDate() - (8 * 7));
            
            let currentWeekStartDateInitializer = new Date(eightWeeksBeforeMarathon);

            const trainingData = [];
            for (let i = 0; i < 8; i++) {
                const weekData = {
                    week: i + 1,
                    longRun: [15, 17, 20, 22, 25, 30, 20, 12][i],
                    totalKm: [51, 55, 60, 64, 69, 76, 55, 42][i],
                    keyWorkout: ["Tempo", "Intervaly", "Tempo", "Intervaly", "Tempo", "Tempo", "Intervaly", "Ľahký beh"][i],
                    startDate: new Date(currentWeekStartDateInitializer)
                };
                trainingData.push(weekData);
                currentWeekStartDateInitializer.setDate(currentWeekStartDateInitializer.getDate() + 7);
            }

            const planDetailsTemplate = {
                pondelok: { title: "Beh + Sila", icon: "🏋️", details: "Ráno 5 km beh do fitka, 1 hod. silový tréning, 5 km beh domov.", baseKm: 10, type: ["run", "strength"] },
                utorok: { title: "Regenerácia", icon: "🍃", details: "Ľahký regeneračný beh 6-8 km v konverzačnom tempe.", baseKm: 8, type: ["run"] },
                streda: { title: "Beh + Sila", icon: "🏋️", details: "Ráno 5 km beh do fitka, 1 hod. silový tréning, 5 km beh domov.", baseKm: 10, type: ["run", "strength"] },
                stvrtek: { title: "Kvalita", icon: "⚡️", details: "Tempo beh alebo intervaly. Celkovo 8-12 km.", baseKm: 10, type: ["run"] },
                piatok: { title: "Voľno", icon: "🧘", details: "Úplné voľno alebo aktívna regenerácia (prechádzka, joga).", baseKm: 0, type: ["rest"] },
                sobota: { title: "Dlhý Beh", icon: "🏃‍♂️", details: "Najdôležitejší tréning týždňa. Pomalé, konverzačné tempo.", baseKm: 0, type: ["long_run", "run"] },
                nedela: { title: "Voľno", icon: "🧘", details: "Úplné voľno alebo aktívna regenerácia (prechádzka, bicykel).", baseKm: 0, type: ["rest"] },
            };

            let currentWeek = 0;
            const completedActivities = JSON.parse(localStorage.getItem('completedActivities')) || {};

            const planContainer = document.getElementById('plan-container');
            const weekNavContainer = document.getElementById('week-nav-container');
            const totalKmEl = document.getElementById('total-km');
            const longRunKmEl = document.getElementById('long-run-km');
            const keyWorkoutEl = document.getElementById('key-workout');
            const metricsTitleEl = document.getElementById('metrics-title');
            const summaryContentEl = document.getElementById('summary-content');

            function formatDate(date) {
                return date.toLocaleDateString('sk-SK', { day: 'numeric', month: 'numeric', year: 'numeric' });
            }

            function getUniqueActivityId(week, day, dateObj) {
                // Generates a clean ID using ISO date format for uniqueness and selector safety
                return `week_${week}_day_${day}_${dateObj.toISOString().slice(0, 10)}`;
            }

            function toggleCompletion(activityId, isCompleted) {
                completedActivities[activityId] = isCompleted;
                localStorage.setItem('completedActivities', JSON.stringify(completedActivities));
                renderSummary();
            }

            function renderWeek(weekIndex) {
                currentWeek = weekIndex;
                const weekData = trainingData[weekIndex];
                planContainer.innerHTML = '';

                const weekPlan = JSON.parse(JSON.stringify(planDetailsTemplate));
                weekPlan.sobota.baseKm = weekData.longRun;
                if (weekIndex >= 6) { // Tapering
                    weekPlan.utorok.baseKm = 6;
                    weekPlan.stvrtek.baseKm = 8;
                    if (weekIndex === 7) { // Race week (Week 8)
                        weekPlan.stvrtek.details = "Veľmi ľahký beh na 6-8 km.";
                        weekPlan.pondelok.baseKm = 8;
                        weekPlan.streda.baseKm = 8;
                        weekPlan.nedela.details = "Maratón v Lisabone!";
                        weekPlan.nedela.title = "Preteky";
                        weekPlan.nedela.icon = "🏅";
                        weekPlan.nedela.type = ["race", "run"];
                    }
                }

                const daysOfWeek = ['pondelok', 'utorok', 'streda', 'stvrtek', 'piatok', 'sobota', 'nedela'];
                const currentWeekStartDate = new Date(weekData.startDate);

                daysOfWeek.forEach((day, dayIndex) => {
                    const dayData = weekPlan[day];
                    const card = document.createElement('div');
                    
                    const specificDayDate = new Date(currentWeekStartDate);
                    specificDayDate.setDate(currentWeekStartDate.getDate() + dayIndex);
                    const formattedDate = formatDate(specificDayDate);

                    const activityId = getUniqueActivityId(weekData.week, day, specificDayDate);
                    const isCompleted = completedActivities[activityId] || false;

                    card.className = `bg-white p-4 rounded-xl shadow-md flex flex-col h-full ${isCompleted ? 'card-completed' : ''}`;
                    let dayTitle = day.charAt(0).toUpperCase() + day.slice(1);
                    
                    let kmText = dayData.baseKm > 0 ? `<p class="font-semibold text-blue-500">${dayData.baseKm} km</p>` : `<p class="font-semibold text-gray-400">Voľno</p>`;
                    if (day === 'sobota') {
                         kmText = `<p class="font-bold text-2xl text-green-600">${dayData.baseKm} km</p>`;
                    }
                    if (weekIndex === 7 && day === 'nedela') { // Special for marathon day
                         kmText = `<p class="font-bold text-2xl text-yellow-600">42.2 km</p>`;
                    }

                    card.innerHTML = `
                        <div class="flex-grow">
                            <div class="flex justify-between items-center mb-2">
                                <h4 class="text-lg font-bold">${dayTitle}</h4>
                                <span class="card-icon">${dayData.icon}</span>
                            </div>
                            <p class="day-date mb-2">${formattedDate}</p>
                            <h5 class="font-semibold text-gray-700 mb-2">${dayData.title}</h5>
                            <p class="text-gray-600 text-sm">${dayData.details}</p>
                        </div>
                        <div class="checkbox-container">
                            <label for="${activityId}" class="text-gray-600 cursor-pointer">Splnené</label>
                            <input type="checkbox" id="${activityId}" data-activity-id="${activityId}" ${isCompleted ? 'checked' : ''}>
                        </div>
                    `;
                    planContainer.appendChild(card);

                    const checkbox = card.querySelector(`#${activityId}`);
                    if (checkbox) {
                        checkbox.addEventListener('change', (event) => {
                            toggleCompletion(event.target.dataset.activityId, event.target.checked);
                            card.classList.toggle('card-completed', event.target.checked);
                        });
                    }
                });

                totalKmEl.textContent = `${weekData.totalKm} km`;
                longRunKmEl.textContent = `${weekData.longRun} km`;
                keyWorkoutEl.textContent = weekData.keyWorkout;
                metricsTitleEl.textContent = `Prehľad Týždňa ${weekData.week} (${formatDate(weekData.startDate)})`;

                updateActiveNavButton();
                renderSummary();
            }

            function setupNavigation() {
                weekNavContainer.innerHTML = '';
                trainingData.forEach((week, index) => {
                    const button = document.createElement('button');
                    // Changed this line to remove the date
                    button.textContent = `Týždeň ${week.week}`; 
                    button.className = 'nav-button px-4 py-2 bg-white rounded-lg shadow-sm font-medium text-gray-700 hover:bg-blue-500 hover:text-white';
                    button.onclick = () => renderWeek(index);
                    weekNavContainer.appendChild(button);
                });
            }
            
            function updateActiveNavButton() {
                const buttons = weekNavContainer.querySelectorAll('button');
                buttons.forEach((btn, index) => {
                    if (index === currentWeek) {
                        btn.classList.add('active');
                    } else {
                        btn.classList.remove('active');
                    }
                });
            }

            function renderSummary() {
                const summaryCounts = {
                    total: { run: 0, strength: 0, long_run: 0, rest: 0, race: 0 },
                    completed: { run: 0, strength: 0, long_run: 0, rest: 0, race: 0 }
                };

                trainingData.forEach(weekData => {
                    const weekPlan = JSON.parse(JSON.stringify(planDetailsTemplate));
                    weekPlan.sobota.baseKm = weekData.longRun;
                    if (weekData.week >= 7) { // Tapering
                        weekPlan.utorok.baseKm = 6;
                        weekPlan.stvrtek.baseKm = 8;
                        if (weekData.week === 8) { // Race week
                            weekPlan.pondelok.baseKm = 8;
                            weekPlan.streda.baseKm = 8;
                            weekPlan.nedela.type = ["race", "run"];
                        }
                    }

                    const daysOfWeek = ['pondelok', 'utorok', 'streda', 'stvrtek', 'piatok', 'sobota', 'nedela'];
                    const currentWeekStartDate = new Date(weekData.startDate);

                    daysOfWeek.forEach((day, dayIndex) => {
                        const dayData = weekPlan[day];
                        const specificDayDate = new Date(currentWeekStartDate);
                        specificDayDate.setDate(currentWeekStartDate.getDate() + dayIndex);
                        
                        const activityId = getUniqueActivityId(weekData.week, day, specificDayDate);
                        const isCompleted = completedActivities[activityId] || false;

                        if (dayData.type) {
                            dayData.type.forEach(type => {
                                if (summaryCounts.total[type] !== undefined) {
                                    summaryCounts.total[type]++;
                                    if (isCompleted) {
                                        summaryCounts.completed[type]++;
                                    }
                                }
                            });
                        }
                    });
                });

                summaryContentEl.innerHTML = `
                    <div class="bg-gray-50 p-4 rounded-lg shadow-sm">
                        <p class="text-gray-500">Bežecké tréningy</p>
                        <p class="text-2xl font-bold text-blue-600">${summaryCounts.completed.run} / ${summaryCounts.total.run}</p>
                    </div>
                    <div class="bg-gray-50 p-4 rounded-lg shadow-sm">
                        <p class="text-gray-500">Silové tréningy</p>
                        <p class="text-2xl font-bold text-red-600">${summaryCounts.completed.strength} / ${summaryCounts.total.strength}</p>
                    </div>
                    <div class="bg-gray-50 p-4 rounded-lg shadow-sm">
                        <p class="text-gray-500">Dlhé behy</p>
                        <p class="text-2xl font-bold text-green-600">${summaryCounts.completed.long_run} / ${summaryCounts.total.long_run}</p>
                    </div>
                     <div class="bg-gray-50 p-4 rounded-lg shadow-sm">
                        <p class="text-gray-500">Dni voľna</p>
                        <p class="text-2xl font-bold text-purple-600">${summaryCounts.completed.rest} / ${summaryCounts.total.rest}</p>
                    </div>
                    ${summaryCounts.total.race > 0 ? `
                    <div class="bg-gray-50 p-4 rounded-lg shadow-sm">
                        <p class="text-gray-500">Preteky</p>
                        <p class="text-2xl font-bold text-yellow-600">${summaryCounts.completed.race} / ${summaryCounts.total.race}</p>
                    </div>` : ''}
                `;
            }


            function createProgressionChart() {
                const ctx = document.getElementById('longRunChart').getContext('2d');
                new Chart(ctx, {
                    type: 'line',
                    data: {
                        labels: trainingData.map(w => `Týždeň ${w.week}`),
                        datasets: [{
                            label: 'Vzdialenosť dlhého behu (km)',
                            data: trainingData.map(w => w.longRun),
                            borderColor: '#16a34a',
                            backgroundColor: 'rgba(22, 163, 74, 0.1)',
                            fill: true,
                            tension: 0.3,
                            borderWidth: 3
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        scales: {
                            y: {
                                beginAtZero: true,
                                title: {
                                    display: true,
                                    text: 'Vzdialenosť (km)'
                                }
                            }
                        },
                        plugins: {
                            legend: {
                                display: false
                            },
                            tooltip: {
                                callbacks: {
                                    label: function(context) {
                                        return ` Dĺžka: ${context.parsed.y} km`;
                                    }
                                }
                            }
                        }
                    }
                });
            }

            function startCountdown() {
                const countdownEl = document.getElementById('countdown');

                function update() {
                    const now = new Date();
                    const diff = marathonDate - now;

                    if (diff <= 0) {
                        countdownEl.innerHTML = "Veľa šťastia na štarte!";
                        return;
                    }

                    const days = Math.floor(diff / (1000 * 60 * 60 * 24));
                    const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                    const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));

                    countdownEl.innerHTML = `🏁 Odpočet do štartu: <strong>${days}</strong> dní <strong>${hours}</strong> hodín <strong>${minutes}</strong> minút`;
                }

                update();
                setInterval(update, 60000);
            }

            setupNavigation();
            renderWeek(0);
            createProgressionChart();
            startCountdown();
            renderSummary(); // Initial render of the summary
        });
    </script>
</body>
</html>
