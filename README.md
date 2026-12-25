<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>তন্ত্র জগৎ - আধ্যাত্মিক যোগাযোগ ও পরামর্শ</title>
    <style>
        @import url('https://googleapis.com');

        body {
            font-family: 'Hind Siliguri', sans-serif;
            background: linear-gradient(135deg, #fffdf5 0%, #fef9c3 50%, #fde68a 100%);
            color: #1f2937;
            margin: 0;
            padding: 15px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .main-wrapper {
            background-color: #fffef9;
            max-width: 650px;
            width: 100%;
            border-radius: 20px;
            border: 5px solid #15803d;
            outline: 3px solid #eab308;
            outline-offset: -8px;
            box-shadow: 0 15px 40px rgba(21, 128, 61, 0.2), 0 0 25px rgba(234, 179, 8, 0.35);
            overflow: hidden;
            position: relative;
        }

        /* মিউজিক কন্ট্রোল বাটন */
        .music-btn {
            position: fixed;
            bottom: 18px;
            right: 18px;
            background: linear-gradient(to right, #14532d, #15803d);
            color: #fef08a;
            border: 2px solid #facc15;
            padding: 10px 15px;
            border-radius: 30px;
            font-family: inherit;
            font-size: 14px;
            font-weight: 700;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0,0,0,0.35);
            z-index: 999;
        }

        .header-banner {
            background: linear-gradient(180deg, #fef08a 0%, #fde047 45%, #fef9c3 100%);
            padding: 25px 15px 22px 15px;
            text-align: center;
            border-bottom: 4px solid #15803d;
        }

        .header-title h1 {
            margin: 0;
            font-size: 42px;
            font-weight: 700;
            color: #14532d;
            text-shadow: 1px 2px 0px #ffffff, 0 4px 10px rgba(234, 179, 8, 0.6);
            letter-spacing: 1.5px;
        }

        .header-title p {
            margin: 4px 0 18px 0;
            font-size: 16px;
            font-weight: 600;
            color: #854d0e;
        }

        .deity-banner-box {
            max-width: 440px;
            margin: 0 auto;
            border-radius: 16px;
            border: 4px solid #15803d;
            box-shadow: 0 0 0 3px #facc15, 0 8px 20px rgba(0, 0, 0, 0.25);
            overflow: hidden;
            background-color: #fef3c7;
        }

        .deity-banner-img {
            width: 100%;
            height: auto;
            display: block;
            object-fit: cover;
        }

        .deity-caption {
            background: linear-gradient(to right, #14532d, #166534, #14532d);
            color: #fef08a;
            font-size: 14px;
            font-weight: 600;
            padding: 6px 10px;
        }

        .form-content {
            padding: 25px 30px;
        }

        .form-intro {
            text-align: center;
            background: linear-gradient(to right, #f0fdf4, #fefce8, #f0fdf4);
            border: 1.5px solid #86efac;
            padding: 10px;
            border-radius: 10px;
            margin-bottom: 22px;
            color: #166534;
            font-weight: 700;
            font-size: 16px;
        }

        .section-heading {
            color: #15803d;
            font-size: 19px;
            font-weight: 700;
            border-bottom: 2px solid #eab308;
            padding-bottom: 5px;
            margin-bottom: 15px;
            margin-top: 22px;
        }

        .section-heading:first-of-type {
            margin-top: 0;
        }

        .form-group {
            margin-bottom: 16px;
        }

        label {
            display: block;
            font-weight: 600;
            margin-bottom: 6px;
            color: #1f2937;
            font-size: 15px;
        }

        input[type="text"],
        input[type="tel"],
        select,
        textarea {
            width: 100%;
            padding: 12px;
            border: 1.5px solid #d4af37;
            border-radius: 8px;
            font-size: 15px;
            font-family: inherit;
            box-sizing: border-box;
            background-color: #ffffff;
            transition: all 0.3s;
        }

        input:focus, select:focus, textarea:focus {
            border-color: #15803d;
            box-shadow: 0 0 0 3px rgba(21, 128, 61, 0.15);
            outline: none;
        }

        textarea {
            min-height: 110px;
            resize: vertical;
        }

        .payment-card {
            background: linear-gradient(135deg, #fefce8 0%, #fef08a 100%);
            border: 2px solid #eab308;
            border-radius: 12px;
            padding: 20px 15px;
            text-align: center;
            margin: 20px 0;
            box-shadow: 0 4px 12px rgba(234, 179, 8, 0.2);
        }

        .fee-display {
            font-size: 24px;
            font-weight: 700;
            color: #14532d;
            margin-bottom: 8px;
        }

        .qr-container {
            margin: 12px auto;
            background: #ffffff;
            padding: 10px;
            border-radius: 12px;
            border: 2px solid #15803d;
            display: inline-block;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            cursor: pointer;
        }

        .qr-img {
            width: 210px;
            height: auto;
            border-radius: 8px;
            display: block;
        }

        .btn-upi-pay {
            display: inline-block;
            background: linear-gradient(to right, #1d4ed8, #2563eb);
            color: #ffffff;
            text-decoration: none;
            font-weight: 700;
            font-size: 16px;
            padding: 12px 22px;
            border-radius: 8px;
            margin: 8px 0 12px 0;
            box-shadow: 0 4px 10px rgba(29, 78, 216, 0.3);
        }

        .payment-details-row {
            display: flex;
            flex-direction: column;
            gap: 8px;
            align-items: center;
            margin-top: 8px;
        }

        .gpay-box {
            background-color: #ffffff;
            padding: 8px 14px;
            border-radius: 8px;
            border: 1.5px solid #15803d;
            font-size: 15px;
            max-width: 100%;
            word-break: break-all;
        }

        .gpay-number {
            font-weight: 700;
            color: #1d4ed8;
        }

        .copy-btn {
            background-color: #15803d;
            color: white;
            border: none;
            padding: 4px 10px;
            border-radius: 6px;
            font-size: 12.5px;
            font-weight: 600;
            cursor: pointer;
            margin-left: 6px;
        }

        .file-upload-box {
            background-color: #f0fdf4;
            padding: 12px;
            border-radius: 8px;
            border: 1.5px dashed #16a34a;
        }

        .checkbox-group {
            display: flex;
            align-items: flex-start;
            gap: 10px;
            background-color: #fefce8;
            padding: 14px;
            border-radius: 8px;
            border: 1.5px solid #eab308;
            margin: 20px 0;
        }

        .checkbox-group input[type="checkbox"] {
            width: 20px;
            height: 20px;
            margin-top: 2px;
            accent-color: #15803d;
            cursor: pointer;
        }

        .checkbox-group label {
            margin: 0;
            font-size: 14.5px;
            color: #14532d;
            cursor: pointer;
        }

        .btn-whatsapp {
            width: 100%;
            background: linear-gradient(to right, #15803d, #16a34a);
            color: #ffffff;
            border: 2px solid #facc15;
            padding: 15px;
            font-size: 18px;
            font-weight: 700;
            border-radius: 10px;
            cursor: pointer;
            box-shadow: 0 6px 15px rgba(21, 128, 61, 0.35);
        }

        .note-text {
            font-size: 13px;
            color: #4b5563;
            text-align: center;
            margin-top: 12px;
        }

        .footer-bar {
            background: linear-gradient(to right, #14532d, #166534, #14532d);
            text-align: center;
            padding: 12px;
            font-size: 14.5px;
            font-weight: 600;
            color: #fef08a;
            border-top: 3px solid #eab308;
        }

        @media (max-width: 480px) {
            .header-title h1 { font-size: 32px; }
            .form-content { padding: 20px 18px; }
            .qr-img { width: 185px; }
        }
    </style>
</head>
<body onclick="autoStartMusic()">

<!-- মিউজিক চালু/বন্ধ বাটন -->
<button type="button" class="music-btn" id="musicToggle" onclick="toggleMusic(event)">🔊 আধ্যাত্মিক সুর</button>

<div class="main-wrapper">
    <div class="header-banner">
        <div class="header-title">
            <h1>তন্ত্র জগৎ</h1>
            <p>আধ্যাত্মিক যোগাযোগ ও পরামর্শ</p>
        </div>
        
        <div class="deity-banner-box">
            <img src="deities.jpg.png" alt="মা মনসা, বাবা ভোলেনাথ ও মা তারা" class="deity-banner-img">
            <div class="deity-caption">মা মনসা • বাবা ভোলেনাথ • মা তারা</div>
        </div>
    </div>

    <div class="form-content">
        <div class="form-intro">
            যোগাযোগের ফর্ম — নাম, ঠিকানা, মোবাইল নম্বর ও সমস্যার বিবরণ
        </div>

        <form id="tantraForm" onsubmit="sendToWhatsApp(event)">
            
            <div class="section-heading">১. আপনার ব্যক্তিগত তথ্য</div>
            
            <div class="form-group">
                <label for="name">আপনার সম্পূর্ণ নাম *</label>
                <input type="text" id="name" placeholder="এখানে আপনার নাম লিখুন" required>
            </div>

            <div class="form-group">
                <label for="phone">মোবাইল নম্বর *</label>
                <input type="tel" id="phone" placeholder="আপনার ১০ সংখ্যার মোবাইল নম্বর" required>
            </div>

            <div class="form-group">
                <label for="address">সম্পূর্ণ ঠিকানা *</label>
                <input type="text" id="address" placeholder="গ্রাম/শহর, পোস্ট, থানা, জেলা ও পিন কোড" required>
            </div>

            <div class="section-heading">২. সমস্যার বিবরণ ও সদস্য সংখ্যা</div>

            <div class="form-group">
                <label for="members">কতজনের সমস্যা? নির্বাচন করুন *</label>
                <select id="members" onchange="updateFee()" required>
                    <option value="1-2">১ থেকে ২ জন (ফি: ₹১,৫০০)</option>
                    <option value="3+">২ জনের বেশি / ৩ বা তার বেশি জন (ফি: ₹২,১০০)</option>
                </select>
            </div>

            <div class="form-group">
                <label for="problem">সমস্যার বিবরণ লিখুন *</label>
                <textarea id="problem" placeholder="আপনার কথা বিস্তারিত লিখুন..." required></textarea>
            </div>

            <div class="section-heading">৩. পেমেন্ট ও স্ক্রিনশট আপলোড</div>

            <div class="payment-card">
                <div class="fee-display" id="feeText">প্রদেয় পরামর্শ ফি: ₹১,৫০০</div>
                <p style="margin: 0; font-size: 14.5px; color: #374151; font-weight: 600;">QR কোডে হাত দিন অথবা নিচের বাটনে চাপ দিয়ে সরাসরি পেমেন্ট করুন:</p>
                
                <a id="qrPayLink" href="upi://pay?pa=prasenjitsarkarnice@okhdfcbank&pn=Prasenjit%20Sarkar&am=1500&cu=INR" class="qr-container">
                    <img src="qr.jpg~2.jpg" alt="GPay QR Code" class="qr-img">
                </a>
                <br>
                <a id="btnPayLink" href="upi://pay?pa=prasenjitsarkarnice@okhdfcbank&pn=Prasenjit%20Sarkar&am=1500&cu=INR" class="btn-upi-pay">💳 সরাসরি অনলাইন পেমেন্ট করুন (₹১,৫০০)</a>

                <div class="payment-details-row">
                    <div class="gpay-box">
                        <span>UPI ID: </span>
                        <span class="gpay-number" id="upiId">prasenjitsarkarnice@okhdfcbank</span>
                        <button type="button" class="copy-btn" onclick="copyText('upiId')">কপি</button>
                    </div>
                    <div class="gpay-box">
                        <span>GPay নম্বর: </span>
                        <span class="gpay-number" id="gpayNum">7602767063</span>
                        <button type="button" class="copy-btn" onclick="copyText('gpayNum')">কপি</button>
                    </div>
                </div>
            </div>

            <div class="form-group">
                <label for="screenshot">পেমেন্টের স্ক্রিনশট আপলোড করুন *</label>
                <div class="file-upload-box">
                    <input type="file" id="screenshot" accept="image/*" required>
                </div>
            </div>

            <div class="checkbox-group">
                <input type="checkbox" id="confirmCheck" required>
                <label for="confirmCheck">আমি নিশ্চিত করছি যে, দেওয়া সমস্ত তথ্য সঠিক এবং পেমেন্ট সম্পন্ন করেছি। *</label>
            </div>

            <button type="submit" class="btn-whatsapp">WhatsApp-এ তথ্য পাঠান ও সাবমিট করুন</button>
            <p class="note-text">* বাটনে ক্লিক করলে আপনার WhatsApp খুলে যাবে। সেখানে গিয়ে আপলোড করা পেমেন্ট স্ক্রিনশটটিও সাথে অ্যাটাচ করে সেন্ড করে দেবেন।</p>
        </form>
    </div>

    <div class="footer-bar">
        ॥ জয় মা মনসা • জয় বাবা ভোলেনাথ • জয় মা তারা ॥
    </div>
</div>

<script>
    // আধ্যাত্মিক তানপুরা ও ঘণ্টার হালকা সুর (Web Audio API)
    let audioCtx = null;
    let isPlaying = false;
    let userMuted = false;
    let bellTimer = null;
    let masterGain = null;

    function startSpiritualSound() {
        if (isPlaying) return;
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        if (!audioCtx) audioCtx = new AudioContext();
        if (audioCtx.state === 'suspended') audioCtx.resume();

        masterGain = audioCtx.createGain();
        masterGain.gain.setValueAtTime(0.06, audioCtx.currentTime); // একদম হালকা ও মিষ্টি ভলিউম
        masterGain.connect(audioCtx.destination);

        // গভীর 'ওঁ' / তানপুরার সুর (136.1 Hz - Om Frequency)
        const freqs = [136.1, 204.15, 272.2];
        freqs.forEach(f => {
            const osc = audioCtx.createOscillator();
            const g = audioCtx.createGain();
            osc.type = 'sine';
            osc.frequency.value = f;
            g.gain.value = 0.25;
            osc.connect(g);
            g.connect(masterGain);
            osc.start();
        });

        // প্রতি ৭ সেকেন্ড পরপর হালকা মন্দিরের ঘণ্টার ধ্বনি
        function playBell() {
            if (!isPlaying) return;
            const now = audioCtx.currentTime;
            const bellOsc = audioCtx.createOscillator();
            const bellGain = audioCtx.createGain();
            bellOsc.type = 'sine';
            bellOsc.frequency.setValueAtTime(816.6, now);
            bellGain.gain.setValueAtTime(0.001, now);
            bellGain.gain.exponentialRampToValueAtTime(0.25, now + 0.05);
            bellGain.gain.exponentialRampToValueAtTime(0.0001, now + 3.5);
            bellOsc.connect(bellGain);
            bellGain.connect(masterGain);
            bellOsc.start(now);
            bellOsc.stop(now + 3.6);
        }

        playBell();
        bellTimer = setInterval(playBell, 7000);
        isPlaying = true;
        document.getElementById('musicToggle').innerText = '🔊 সুর চলছে (বন্ধ করুন)';
    }

    function stopSpiritualSound() {
        if (audioCtx) {
            audioCtx.close();
            audioCtx = null;
        }
        clearInterval(bellTimer);
        isPlaying = false;
        document.getElementById('musicToggle').innerText = '🔇 সুর চালু করুন';
    }

    function autoStartMusic() {
        if (!isPlaying && !userMuted) {
            startSpiritualSound();
        }
    }

    function toggleMusic(e) {
        e.stopPropagation();
        if (isPlaying) {
            userMuted = true;
            stopSpiritualSound();
        } else {
            userMuted = false;
            startSpiritualSound();
        }
    }

    function updateFee() {
        const members = document.getElementById("members").value;
        const feeText = document.getElementById("feeText");
        const qrPayLink = document.getElementById("qrPayLink");
        const btnPayLink = document.getElementById("btnPayLink");

        if (members === "1-2") {
            feeText.innerText = "প্রদেয় পরামর্শ ফি: ₹১,৫০০";
            btnPayLink.innerText = "💳 সরাসরি অনলাইন পেমেন্ট করুন (₹১,৫০০)";
            const link1500 = "upi://pay?pa=prasenjitsarkarnice@okhdfcbank&pn=Prasenjit%20Sarkar&am=1500&cu=INR";
            qrPayLink.href = link1500;
            btnPayLink.href = link1500;
        } else {
            feeText.innerText = "প্রদেয় পরামর্শ ফি: ₹২,১০০";
            btnPayLink.innerText = "💳 সরাসরি অনলাইন পেমেন্ট করুন (₹২,১০০)";
            const link2100 = "upi://pay?pa=prasenjitsarkarnice@okhdfcbank&pn=Prasenjit%20Sarkar&am=2100&cu=INR";
            qrPayLink.href = link2100;
            btnPayLink.href = link2100;
        }
    }

    function copyText(elementId) {
        const text = document.getElementById(elementId).innerText;
        navigator.clipboard.writeText(text);
        alert("কপি হয়েছে: " + text);
    }

    function sendToWhatsApp(event) {
        event.preventDefault();

        const name = document.getElementById("name").value.trim();
        const phone = document.getElementById("phone").value.trim();
        const address = document.getElementById("address").value.trim();
        const membersSelect = document.getElementById("members");
        const memberText = membersSelect.options[membersSelect.selectedIndex].text;
        const problem = document.getElementById("problem").value.trim();
        const screenshotInput = document.getElementById("screenshot");
        const isChecked = document.getElementById("confirmCheck").checked;

        if (screenshotInput.files.length === 0) {
            alert("দয়া করে পেমেন্টের স্ক্রিনশট আপলোড করুন!");
            return;
        }

        if (!isChecked) {
            alert("দয়া করে নিচের বক্সে টিক চিহ্ন দিন!");
            return;
        }

        const whatsappNumber = "917602767063";

        const message = `*॥ তন্ত্র জগৎ - নতুন পরামর্শ আবেদন ॥*%0A%0A` +
                        `*নাম:* ${encodeURIComponent(name)}%0A` +
                        `*মোবাইল:* ${encodeURIComponent(phone)}%0A` +
                        `*ঠিকানা:* ${encodeURIComponent(address)}%0A` +
                        `*সদস্য ও ফি:* ${encodeURIComponent(memberText)}%0A` +
                        `*সমস্যার বিবরণ:* ${encodeURIComponent(problem)}%0A%0A` +
                        `✅ _আমি পেমেন্ট সম্পন্ন করেছি এবং নিচে স্ক্রিনশটটি পাঠাচ্ছি।_`;

        alert("আপনার তথ্য তৈরি হয়ে গেছে! এখন আপনার WhatsApp ওপেন হবে। মেসেজটি পাঠানোর সাথে পেমেন্ট স্ক্রিনশটটিও পাঠিয়ে দেবেন।");

        const whatsappURL = "https://wa.me" + whatsappNumber + "?text=" + message;
        window.open(whatsappURL, "_blank");
    }
</script>

</body>
</html>
