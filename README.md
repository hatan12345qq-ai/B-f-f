<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Best Friends Forever</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #0b0f19;
            overflow: hidden;
            font-family: 'Arial', sans-serif;
        }

        /* Hiệu ứng bầu trời đêm & hiệu ứng hoa/cỏ phía dưới */
        .night {
            position: fixed;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            z-index: 1;
            pointer-events: none;
        }

        /* Khung chứa phong bì */
        .wrapper {
            position: relative;
            width: 300px;
            height: 200px;
            background-color: #f08080;
            border-bottom-left-radius: 10px;
            border-bottom-right-radius: 10px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.5);
            z-index: 10;
        }

        /* Nắp phong bì phía trên khi mở */
        .lid {
            position: absolute;
            height: 0;
            width: 0;
            top: 0;
            left: 0;
            border-right: 150px solid transparent;
            border-bottom: 100px solid transparent;
            border-left: 150px solid transparent;
            transform-origin: top;
            transition: transform 0.5s ease;
        }

        .lid.one {
            border-top: 100px solid #f08080;
            z-index: 13;
        }

        .lid.two {
            border-top: 100px solid #e06666;
            z-index: 11;
        }

        /* Mép phong bì bên trong */
        .envelope {
            position: absolute;
            height: 0;
            width: 0;
            top: 0;
            left: 0;
            border-top: 100px solid transparent;
            border-right: 150px solid #f4978e;
            border-bottom: 100px solid #f4978e;
            border-left: 150px solid #f8ad9d;
            z-index: 12;
            border-bottom-left-radius: 10px;
            border-bottom-right-radius: 10px;
        }

        /* Bức thư bên trong */
        .letter {
            position: absolute;
            top: 10px;
            left: 15px;
            width: 270px;
            height: 180px;
            background-color: #fff;
            border-radius: 8px;
            z-index: 11;
            transition: transform 0.6s ease;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }

        .letter p {
            font-size: 20px;
            font-weight: bold;
            color: #d81b60;
            text-align: center;
            line-height: 1.4;
        }

        /* Các nút bấm */
        .buttons {
            position: absolute;
            bottom: 80px;
            z-index: 20;
        }

        button {
            padding: 10px 25px;
            font-size: 16px;
            font-weight: bold;
            color: #fff;
            background-color: #ff4757;
            border: none;
            border-radius: 20px;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(255, 71, 87, 0.4);
            outline: none;
            transition: background 0.3s ease;
        }

        button:hover {
            background-color: #e84118;
        }

        /* Trạng thái khi bấm Mở (Open) */
        .wrapper.open .lid.one {
            transform: rotateX(180deg);
            z-index: 10;
        }

        .wrapper.open .letter {
            transform: translateY(-130px);
            z-index: 12;
        }
    </style>
</head>
<body>

    <div class="night"></div>

    <div class="text">
        <div class="wrapper" id="envelopeWrapper">
            <div class="lid one"></div>
            <div class="lid two"></div>
            <div class="envelope"></div>
            <div class="letter">
                <p>Best Friends Forever 💕</p>
            </div>
        </div>
    </div>

    <div class="buttons">
        <button id="openBtn">Open</button>
        <button id="closeBtn" style="display: none;">Close</button>
    </div>

    <script>
        const wrapper = document.getElementById('envelopeWrapper');
        const openBtn = document.getElementById('openBtn');
        const closeBtn = document.getElementById('closeBtn');

        openBtn.addEventListener('click', () => {
            wrapper.classList.add('open');
            openBtn.style.display = 'none';
            closeBtn.style.display = 'inline-block';
        });

        closeBtn.addEventListener('click', () => {
            wrapper.classList.remove('open');
            closeBtn.style.display = 'none';
            openBtn.style.display = 'inline-block';
        });
    </script>
</body>
</html>
# B-f-f
