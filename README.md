# all1<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>JKS Group Dashboard</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f7fafc;
            margin: 0;
        }
        .dashboard-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: #e3effa;
            padding: 16px 36px;
            font-size: 1.12em;
            font-weight: 600;
            color: #2e6aa7;
            border-bottom: 3px solid #7fd0f0;
        }
        .product-display {
            border: 2px solid #7fd0f0;
            border-radius: 8px;
            margin: 24px auto 34px auto;
            padding: 25px 0;
            width: 80%;
            background: #fff;
            text-align: center;
            font-size: 1.2em;
            color: #316796;
            font-weight: 500;
        }
        .services-grid {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 28px;
            margin: 10px auto 0 auto;
            width: 90%;
        }
        .service-box {
            background: #f4fafe;
            border: 2px solid #85bbeb;
            border-radius: 10px;
            min-width: 180px;
            padding: 17px 12px;
            text-align: center;
            font-size: 1.05em;
            font-weight: 500;
            color: #205081;
            box-shadow: 0 2px 8px #dde8f9;
            cursor: pointer;
        }
        .footer-row {
            display: flex;
            justify-content: center;
            gap: 24px;
            margin: 32px auto 10px auto;
            width: 80%;
        }
        .footer-box {
            background: #e6f3fd;
            color: #19507a;
            border: 2px solid #6aaed6;
            border-radius: 8px;
            padding: 10px 18px;
            font-size: 1em;
            font-weight: 600;
            text-align: center;
        }
        .join-btn {
            margin-left: 16px;
            background: #003f7d;
            color: #fff;
            border: none;
            border-radius: 8px;
            padding: 10px 18px;
            font-size: 1em;
            font-weight: 600;
            cursor: pointer;
            box-shadow: 0 2px 8px #b5dafe;
        }
        /* Loans & Insurance section styles */
        #loans-insurance-container {
            display: none;
            margin: 24px auto;
            width: 80%;
            background: #f8fafc;
            border: 2px solid #51baf6;
            border-radius: 7px;
            padding: 17px;
        }
        .main-title {
            color: #275db2;
            font-weight: 650;
            font-size: 1.4em;
            text-align: center;
            margin-bottom: 16px;
        }
        .display-bar {
            margin-bottom: 24px;
            width: 100%;
            text-align: center;
            border-radius: 7px;
            background: #f6fdfe;
            padding: 17px 0;
            color: #295176;
            font-weight: 500;
            font-size: 1.13em;
            border: 2px solid #51baf6;
        }
        .sections-container {
            display: flex;
            justify-content: space-around;
            gap: 38px;
            margin: 0 auto;
            padding-bottom: 32px;
            flex-wrap: wrap;
        }
        .section-box {
            background: #fcfdff;
            border: 2px solid #6eb7e7;
            border-radius: 11px;
            min-width: 310px;
            max-width: 350px;
            padding: 29px 18px 18px 24px;
            box-shadow: 0 2px 14px #daeefd60;
        }
        .section-title {
            background: #479ede;
            color: #fff;
            font-size: 1.18em;
            font-weight: 600;
            padding: 9px 0;
            border-radius: 8px;
            text-align: center;
            margin-bottom: 18px;
        }
        .steps-list {
            font-size: 1.03em;
            color: #273965;
            margin-left: 8px;
            margin-bottom: 8px;
        }
        ul {
            margin: 0 0 8px 23px;
            padding: 0;
        }
        @media (max-width: 950px) {
            .sections-container {
                flex-direction: column;
                align-items: center;
                gap: 18px;
                width: 98%;
            }
            .section-box {
                min-width: 97%;
                max-width: 99%;
            }
        }
    </style>
</head>
<body>
    <div class="dashboard-header">
        <span>Profile</span>
        <span>Add Cash</span>
    </div>
    <div class="product-display">
        Add (or) product display
    </div>
    <div class="services-grid">
        <div class="service-box">My E-commerce</div>
        <div class="service-box">My Event & Catering</div>
        <div class="service-box">My Courier & My Riders</div>
        <div class="service-box">My Job Consultancy<br>& My Services</div>
        <div class="service-box">Recharge<br>& Pay Bills</div>
        <div class="service-box">Tours<br>& My Travels</div>
        <div class="service-box">Real Estate<br>& Construction</div>
        <div class="service-box">Investments<br>& Business</div>
        <div class="service-box">My Franchise<br>& My Micro Money</div>
        <div class="service-box" onclick="toggleLoansInsurance()">My Loans<br>& My Insurance</div>
        <div class="service-box">My Games<br>& My Entertainment</div>
    </div>

    <div id="loans-insurance-container">
        <div class="main-title">
            Loans & Insurance<br>&darr;<br>open
        </div>
        <div class="display-bar">
            add display
        </div>
        <div class="sections-container">
            <div class="section-box">
                <div class="section-title">Loans</div>
                <div class="steps-list">
                    &darr; open
                    <ul>
                        <li>Loan</li>
                        <li>Car</li>
                        <li>Bike</li>
                        <li>House</li>
                        <li>Personal</li>
                        <li>Business</li>
                        <li>etc</li>
                    </ul>
                </div>
            </div>
            <div class="section-box">
                <div class="section-title">Insurance</div>
                <div class="steps-list">
                    &darr; open<br>&darr; Location
                    <ul>
                        <li>Health</li>
                        <li>Mobile</li>
                        <li>Car</li>
                        <li>Bike</li>
                        <li>etc</li>
                    </ul>
                </div>
            </div>
        </div>
    </div>

    <div class="footer-row">
        <span class="footer-box">My App</span>
        <span class="footer-box">My Pet & Animals</span>
        <span class="footer-box">Services & Accounts</span>
        <button class="join-btn">Join my club</button>
    </div>

    <script>
        function toggleLoansInsurance() {
            const container = document.getElementById('loans-insurance-container');
            if (container.style.display === 'none' || container.style.display === '') {
                container.style.display = 'block';
            } else {
                container.style.display = 'none';
            }
        }
    </script>
</body>
</html>
