# ga-checker-app
TEST
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>インタラクティブ GA承認チェッカー</title>
    <!-- Chosen Palette: Calm & Professional (Grays, Blues, with Green/Amber accents) -->
    <!-- Application Structure Plan: A top-down narrative structure featuring an initial document type selection, leading to two distinct interactive wizard flows (one for contracts, one for purchase orders). This is followed by a static summary of rules for both types and a data visualization. This step-by-step wizard approach is more user-friendly and less error-prone than a static flowchart, guiding the user through the decision-making process logically and reducing cognitive load, now tailored to specific document types. -->
    <!-- Visualization & Content Choices: [Initial document type selection -> Goal: Organize/Guide -> HTML buttons + JS state management -> User chooses document type -> Justification: Provides clear entry point for branched flows. Each flow (Contract/PO) -> Goal: Organize/Guide -> Interactive JS Wizard -> User clicks through questions -> Justification: More engaging and prevents errors in tracing flow for specific document types. Proportions -> Goal: Inform -> Donut Chart (Chart.js/Canvas) -> Hover for details -> Justification: Provides a quick visual summary of the process's potential outcomes.] -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Noto Sans JP', sans-serif;
            background-color: #f8f9fa;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 400px;
            margin-left: auto;
            margin-right: auto;
            height: 350px;
            max-height: 400px;
        }
        .fade-in {
            animation: fadeIn 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .btn {
            transition: all 0.2s ease-in-out;
        }
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body class="text-gray-800">

    <header class="bg-white shadow-md">
        <div class="container mx-auto px-6 py-4">
            <h1 class="text-2xl md:text-3xl font-bold text-gray-900 text-center">インタラクティブ GA承認チェッカー</h1>
            <p class="text-center text-gray-600 mt-1">あなたの案件がGA承認をスキップ可能か、対話形式で確認します。</p>
        </div>
    </header>

    <main class="container mx-auto px-6 py-8">
        
        <section id="interactive-checker" class="bg-white p-6 md:p-8 rounded-xl shadow-lg mb-12">
            <div id="checker-start">
                <h2 class="text-xl font-bold text-center mb-4 text-blue-800">承認プロセスの確認を開始</h2>
                <p class="text-center text-gray-600 mb-6">以下のボタンを押して、あなたの案件がGA承認をスキップできるか確認を開始してください。</p>
                <div class="flex justify-center">
                    <button id="start-btn" class="btn bg-blue-600 text-white font-bold py-3 px-8 rounded-lg shadow-md hover:bg-blue-700">
                        確認を始める
                    </button>
                </div>
            </div>

            <div id="document-type-selection" class="hidden">
                <h2 class="text-xl font-bold mb-4 text-blue-800 text-center">処理するドキュメントの種類を選択してください</h2>
                <div class="flex justify-center gap-4">
                    <button id="select-contract-btn" class="btn bg-indigo-600 text-white font-bold py-3 px-8 rounded-lg shadow-md hover:bg-indigo-700">
                        契約書
                    </button>
                    <button id="select-po-btn" class="btn bg-purple-600 text-white font-bold py-3 px-8 rounded-lg shadow-md hover:bg-purple-700">
                        発注書
                    </button>
                </div>
            </div>

            <div id="checker-main" class="hidden">
                <div id="question-container" class="text-center">
                    <p id="question-text" class="text-lg md:text-xl font-semibold mb-6 h-16 flex items-center justify-center"></p>
                    <div class="flex justify-center gap-4">
                        <button id="yes-btn" class="btn bg-green-500 text-white font-bold py-3 px-10 rounded-lg shadow-md hover:bg-green-600">はい</button>
                        <button id="no-btn" class="btn bg-red-500 text-white font-bold py-3 px-10 rounded-lg shadow-md hover:bg-red-600">いいえ</button>
                    </div>
                </div>

                <div id="result-container" class="hidden text-center">
                    <h3 id="result-title" class="text-2xl font-bold mb-4"></h3>
                    <p id="result-description" class="text-gray-600 mb-6"></p>
                    <button id="reset-btn" class="btn bg-gray-500 text-white font-bold py-3 px-8 rounded-lg shadow-md hover:bg-gray-600">
                        最初からやり直す
                    </button>
                </div>
            </div>
        </section>

        <section id="summary" class="mb-12">
            <h2 class="text-2xl font-bold text-center mb-6 text-gray-800">承認ルールの概要</h2>
            <div class="grid md:grid-cols-2 gap-8">
                <div class="bg-blue-50 border-l-4 border-blue-500 p-6 rounded-r-lg">
                    <h3 class="text-lg font-bold text-blue-800 mb-2">✅ 契約書ケース：GA承認スキップ可能となる条件</h3>
                    <p class="text-blue-700 mb-4">以下の<strong class="font-bold">全ての条件</strong>を満たす必要があります。</p>
                    <ul class="list-disc list-inside space-y-2 text-gray-700">
                        <li>前回のCnoと完全に同じ条件である</li>
                        <li>受注情報に更新（変化）がない</li>
                        <li>標準契約であり、かつ大金額案件ではない</li>
                    </ul>
                </div>
                <div class="bg-purple-50 border-l-4 border-purple-500 p-6 rounded-r-lg">
                    <h3 class="text-lg font-bold text-purple-800 mb-2">✅ 発注書ケース：GA承認スキップ可能となる条件</h3>
                    <p class="text-purple-700 mb-4">以下の<strong class="font-bold">全ての条件</strong>を満たす必要があります。</p>
                    <ul class="list-disc list-inside space-y-2 text-gray-700">
                        <li>案件が無償トライアルである</li>
                        <li>発注書が存在する</li>
                        <li>リーダーの確認メモが存在する</li>
                        <li>関連エビデンスが明確である</li>
                    </ul>
                </div>
            </div>
            <div class="bg-red-50 border-l-4 border-red-500 p-6 rounded-r-lg mt-8">
                <h3 class="text-lg font-bold text-red-800 mb-2">🛑 GA承認が必須となる条件（共通）</h3>
                <p class="text-red-700 mb-4">いずれかのケースで、上記の「スキップ可能」条件を一つでも満たさない場合、承認が必須です。</p>
            </div>
        </section>

        <section id="data-viz" class="bg-white p-6 md:p-8 rounded-xl shadow-lg">
            <h2 class="text-2xl font-bold text-center mb-2 text-gray-800">承認プロセスの実績（想定）</h2>
            <p class="text-center text-gray-600 mb-6">このプロセスを適用した場合の、承認結果の想定割合です。</p>
            <div class="chart-container">
                <canvas id="approvalChart"></canvas>
            </div>
            <p class="text-center text-gray-600 mt-4 text-sm">このチャートは、プロセスを正しく適用することで、多くの案件で手続きが効率化される可能性を示しています。</p>
        </section>
    </main>

    <footer class="text-center py-6 mt-8 bg-gray-100">
        <p class="text-gray-500">このチェッカーは意思決定を補助するものであり、最終判断は社内規定に従ってください。</p>
    </footer>

    <script>
        const questions = {
            "contract_flow": [
                { text: "前回のCnoと完全に同じ条件ですか？", yes: 1, no: 'mandatory' },
                { text: "受注情報に更新（変化）はありませんか？", yes: 2, no: 'mandatory' },
                { text: "標準契約であり、かつ大金額案件では『ない』ですか？", yes: 'skippable', no: 'mandatory' }
            ],
            "po_flow": [
                { text: "この案件は無償トライアルですか？", yes: 1, no: 'mandatory' },
                { text: "発注書はありますか？", yes: 2, no: 'mandatory' },
                { text: "リーダーの確認メモはありますか？", yes: 3, no: 'mandatory' },
                { text: "関連エビデンスは明確ですか？", yes: 'skippable', no: 'mandatory' }
            ]
        };

        const startBtn = document.getElementById('start-btn');
        const checkerStart = document.getElementById('checker-start');
        const documentTypeSelection = document.getElementById('document-type-selection');
        const selectContractBtn = document.getElementById('select-contract-btn');
        const selectPoBtn = document.getElementById('select-po-btn');
        const checkerMain = document.getElementById('checker-main');
        const questionContainer = document.getElementById('question-container');
        const resultContainer = document.getElementById('result-container');
        const questionText = document.getElementById('question-text');
        const yesBtn = document.getElementById('yes-btn');
        const noBtn = document.getElementById('no-btn');
        const resultTitle = document.getElementById('result-title');
        const resultDescription = document.getElementById('result-description');
        const resetBtn = document.getElementById('reset-btn');

        let currentFlow = null;
        let currentQuestionIndex = 0;

        function showQuestion(index) {
            questionContainer.classList.remove('hidden');
            resultContainer.classList.add('hidden');
            questionText.textContent = currentFlow[index].text;
            questionText.parentElement.classList.add('fade-in');
            setTimeout(() => questionText.parentElement.classList.remove('fade-in'), 500);
        }

        function showResult(resultType) {
            questionContainer.classList.add('hidden');
            resultContainer.classList.remove('hidden');
            resultContainer.classList.add('fade-in');
            setTimeout(() => resultContainer.classList.remove('fade-in'), 500);

            if (resultType === 'skippable') {
                resultTitle.textContent = '✅ GA承認スキップ可能';
                resultTitle.className = 'text-2xl font-bold mb-4 text-green-600';
                resultDescription.textContent = 'おめでとうございます。あなたの案件は全ての条件を満たしたため、GA承認をスキップして手続きを進めることができます。';
            } else {
                resultTitle.textContent = '🛑 GA承認必須';
                resultTitle.className = 'text-2xl font-bold mb-4 text-red-600';
                resultDescription.textContent = 'あなたの案件はGA承認が必要です。規定の承認プロセスに従って手続きを進めてください。';
            }
        }
        
        function handleAnswer(answer) {
            const question = currentFlow[currentQuestionIndex];
            const nextStep = answer ? question.yes : question.no;

            if (typeof nextStep === 'string') {
                showResult(nextStep);
            } else {
                currentQuestionIndex = nextStep;
                showQuestion(currentQuestionIndex);
            }
        }

        startBtn.addEventListener('click', () => {
            checkerStart.classList.add('hidden');
            documentTypeSelection.classList.remove('hidden');
            documentTypeSelection.classList.add('fade-in');
        });

        selectContractBtn.addEventListener('click', () => {
            currentFlow = questions.contract_flow;
            currentQuestionIndex = 0;
            documentTypeSelection.classList.add('hidden');
            checkerMain.classList.remove('hidden');
            showQuestion(currentQuestionIndex);
        });

        selectPoBtn.addEventListener('click', () => {
            currentFlow = questions.po_flow;
            currentQuestionIndex = 0;
            documentTypeSelection.classList.add('hidden');
            checkerMain.classList.remove('hidden');
            showQuestion(currentQuestionIndex);
        });
        
        yesBtn.addEventListener('click', () => handleAnswer(true));
        noBtn.addEventListener('click', () => handleAnswer(false));

        resetBtn.addEventListener('click', () => {
            checkerStart.classList.remove('hidden');
            documentTypeSelection.classList.add('hidden');
            checkerMain.classList.add('hidden');
            resultContainer.classList.add('hidden');
            currentFlow = null;
            currentQuestionIndex = 0;
        });

        const ctx = document.getElementById('approvalChart').getContext('2d');
        new Chart(ctx, {
            type: 'doughnut',
            data: {
                labels: ['GA承認スキップ可能', 'GA承認必須'],
                datasets: [{
                    data: [75, 25],
                    backgroundColor: ['#10B981', '#EF4444'],
                    borderColor: '#ffffff',
                    borderWidth: 4,
                    hoverOffset: 4
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                cutout: '70%',
                plugins: {
                    legend: {
                        position: 'bottom',
                        labels: {
                            padding: 20,
                            font: {
                                size: 14,
                                family: "'Noto Sans JP', sans-serif"
                            }
                        }
                    },
                    tooltip: {
                        callbacks: {
                            title: function(tooltipItems) {
                                return tooltipItems[0].label;
                            }
                        }
                    }
                }
            }
        });
    </script>

</body>
</html>
