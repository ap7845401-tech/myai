<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>লাইভ এআই এক্সপার্ট</title>
    <style>
        body { font-family: 'Segoe UI', sans-serif; background: #020617; color: white; text-align: center; display: flex; align-items: center; justify-content: center; height: 100vh; margin: 0; }
        .card { background: #0f172a; padding: 30px; border-radius: 30px; border: 2px solid #0ea5e9; width: 85%; max-width: 400px; box-shadow: 0 0 30px rgba(14, 165, 233, 0.4); }
        #status { font-size: 18px; color: #38bdf8; margin-bottom: 15px; font-weight: bold; }
        .res-box { background: #1e293b; padding: 20px; border-radius: 15px; min-height: 100px; text-align: left; border-left: 5px solid #0ea5e9; }
        .mic-btn { background: #ef4444; border: none; padding: 20px; border-radius: 50%; font-size: 30px; cursor: pointer; color: white; margin-top: 20px; box-shadow: 0 5px 15px rgba(239, 68, 68, 0.4); }
    </style>
</head>
<body onload="welcome()">
    <div class="card">
        <div id="status">জিনিয়া লাইভ এআই</div>
        <div class="res-box" id="ai-res">অপেক্ষা করছি...</div>
        <button class="mic-btn" onclick="startAI()">🎤</button>
    </div>

    <script>
        const resBox = document.getElementById('ai-res');

        function speak(text) {
            window.speechSynthesis.cancel();
            const speech = new SpeechSynthesisUtterance(text);
            speech.lang = 'bn-BD';
            window.speechSynthesis.speak(speech);
            resBox.innerText = text;
        }

        function welcome() {
            setTimeout(() => { speak("নমস্কার ভাই! আমি লাইভ এআই। বিটকয়েন বা বাজারের লাইভ দাম জানতে আমাকে জিজ্ঞেস করুন।"); }, 1000);
        }

        async function getLivePrices() {
            try {
                const res = await fetch('https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum,dogecoin&vs_currencies=usd');
                return await res.json();
            } catch (e) { return null; }
        }

        function startAI() {
            const recognition = new (window.SpeechRecognition || window.webkitSpeechRecognition)();
            recognition.lang = 'bn-BD';
            recognition.onstart = () => { resBox.innerText = "শুনছি ভাই, বলুন..."; };

            recognition.onresult = async (event) => {
                const msg = event.results[0][0].transcript.toLowerCase();
                
                if (msg.includes("বিটকয়েন") || msg.includes("দাম")) {
                    speak("দাঁড়ান ভাই, লাইভ দাম চেক করছি...");
                    const data = await getLivePrices();
                    if(data) speak(`ভাই, এখন বিটকয়েনের লাইভ দাম হলো ${data.bitcoin.usd} ডলার। ইথেরিয়াম এর দাম ${data.ethereum.usd} ডলার।`);
                } 
                else if (msg.includes("বাজার") || msg.includes("মার্কেট")) {
                    speak("ভাই, গ্লোবাল মার্কেট পজিটিভ আছে। বিটকয়েন এবং ক্রিপ্টো মার্কেট এখন বুলিশ ট্রেন্ডে চলছে।");
                }
                else if (msg.includes("কালকে")) {
                    speak("কালকে মার্কেট ভোলাটাইল থাকতে পারে কারণ গ্লোবাল ইভেন্ট আছে। সাবধানে থাকবেন।");
                }
                else {
                    speak("আমি আপনার কথা বুঝতে পেরেছি ভাই। মার্কেট বা লাইভ দাম নিয়ে আর কি সাহায্য করতে পারি?");
                }
            };
            recognition.start();
        }
    </script>
</body>
</html>
