<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>BanaMoto - Commandez un trajet</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-auth-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-database-compat.js"></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, sans-serif; }
        body { background: linear-gradient(135deg, #667eea, #764ba2); min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 20px; }
        .container { background: white; border-radius: 24px; width: 100%; max-width: 420px; overflow: hidden; box-shadow: 0 20px 60px rgba(0,0,0,0.3); position: relative; min-height: 600px; }
        .header { background: linear-gradient(135deg, #ff7e5f, #feb47b); color: white; padding: 12px 20px; text-align: center; }
        .logo-icon { width: 35px; height: 35px; background: rgba(255,255,255,0.2); border-radius: 10px; display: inline-flex; align-items: center; justify-content: center; font-size: 18px; font-weight: bold; margin-bottom: 4px; }
        .logo-text { font-size: 20px; font-weight: bold; }
        .subtitle { font-size: 10px; opacity: 0.9; margin-top: 2px; }
        .content { padding: 12px; }
        .hidden { display: none !important; }

        .bottom-nav { display: flex; background: #f8f9fa; border-top: 1px solid #eee; position: sticky; bottom: 0; width: 100%; z-index: 100; }
        .bottom-nav button { flex: 1; padding: 10px 0; background: none; border: none; font-size: 11px; font-weight: bold; color: #999; cursor: pointer; transition: 0.3s; display: flex; flex-direction: column; align-items: center; gap: 2px; }
        .bottom-nav button i { font-size: 18px; }
        .bottom-nav button.active { color: #ff6b35; }
        .bottom-nav button:active { transform: scale(0.95); }

        .map-container { height: 160px; border-radius: 12px; overflow: hidden; margin-bottom: 10px; border: 2px solid #ddd; background: #e9ecef; position: relative; }
        #miniMap { height: 100%; width: 100%; }

        .eta-box {
            background: linear-gradient(135deg, #2ecc71, #27ae60);
            border-radius: 10px;
            padding: 8px 12px;
            margin: 8px 0 10px 0;
            color: white;
            display: flex;
            justify-content: space-around;
            align-items: center;
            box-shadow: 0 2px 8px rgba(46, 204, 113, 0.25);
        }
        .eta-box .eta-item { text-align: center; }
        .eta-box .eta-value { font-size: 18px; font-weight: bold; }
        .eta-box .eta-label { font-size: 9px; opacity: 0.8; margin-top: 1px; }
        .eta-box .eta-divider { width: 1px; height: 25px; background: rgba(255,255,255,0.3); }
        .eta-box .eta-icon { font-size: 16px; }

        .request-section { 
            background: #f0f8ff; 
            border-radius: 12px; 
            padding: 12px 15px; 
            margin-bottom: 10px; 
            border: 2px solid #3498db; 
        }
        .form-group { margin-bottom: 8px; }
        .form-group label { display: block; font-size: 11px; font-weight: bold; color: #2c3e50; margin-bottom: 3px; }
        .form-group input { width: 100%; padding: 8px 10px; border: 1px solid #ddd; border-radius: 8px; font-size: 13px; background: white; }
        .form-group input:focus { border-color: #667eea; outline: none; }
        .btn-request { 
            background: linear-gradient(135deg, #2ecc71, #27ae60); 
            color: white; 
            border: none; 
            padding: 10px; 
            border-radius: 8px; 
            font-size: 14px; 
            font-weight: bold; 
            cursor: pointer; 
            width: 100%; 
            margin-top: 4px;
        }
        .btn-request:active { transform: scale(0.98); }
        .btn-request:disabled { background: #95a5a6; cursor: not-allowed; }
        .btn-location { background: #3498db; color: white; border: none; padding: 4px 10px; border-radius: 6px; font-size: 11px; cursor: pointer; margin-top: 3px; }
        .btn-location:active { transform: scale(0.98); }

        .support-btn {
            width: 100%;
            padding: 10px;
            border: none;
            border-radius: 8px;
            font-size: 13px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 8px;
            margin-bottom: 8px;
            background: linear-gradient(135deg, #3498db, #2980b9);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            transition: transform 0.2s;
        }
        .support-btn:active { transform: scale(0.98); }

        .searching-status { text-align: center; padding: 10px 0; }
        .searching-status .spinner { width: 30px; height: 30px; border: 3px solid #f3f3f3; border-top: 3px solid #667eea; border-radius: 50%; animation: spin 1s linear infinite; margin: 0 auto 8px; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        .searching-status .status-text { font-size: 14px; color: #2c3e50; }
        .btn-cancel { background: #e74c3c; color: white; border: none; padding: 6px 14px; border-radius: 6px; font-size: 12px; cursor: pointer; margin-top: 8px; }

        .driver-found-info { text-align: center; padding: 8px 0; }
        .driver-found-info .mini-avatar { width: 40px; height: 40px; background: linear-gradient(135deg, #ff7e5f, #feb47b); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 6px; font-size: 18px; font-weight: bold; color: white; }
        .driver-found-info .mini-name { font-size: 15px; font-weight: bold; }
        .driver-found-info .mini-rating { color: #f39c12; font-size: 12px; }

        .btn-mini { padding: 6px 14px; border: none; border-radius: 6px; font-size: 12px; font-weight: bold; cursor: pointer; margin: 4px; }
        .btn-mini-accept { background: #2ecc71; color: white; }
        .btn-mini-danger { background: #e74c3c; color: white; }

        .scanner-section { text-align: center; margin-top: 5px; }
        .qr-icon { width: 60px; height: 60px; background: #f0f0f0; border-radius: 16px; margin: 0 auto 10px; display: flex; align-items: center; justify-content: center; border: 2px dashed #ccc; }
        .qr-icon i { font-size: 26px; color: #999; }
        .btn-scan { background: linear-gradient(135deg, #667eea, #764ba2); color: white; border: none; padding: 8px; border-radius: 8px; font-size: 13px; font-weight: bold; cursor: pointer; width: 100%; margin-bottom: 6px; }
        .manual-input { display: flex; gap: 8px; margin-bottom: 12px; }
        .manual-input input { flex: 1; padding: 8px; border: 1px solid #ddd; border-radius: 6px; font-size: 13px; text-align: center; }
        .manual-input button { background: #3498db; color: white; border: none; padding: 8px 14px; border-radius: 6px; cursor: pointer; }

        .scanner-modal { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.95); z-index: 3000; display: none; flex-direction: column; align-items: center; justify-content: center; }
        .scanner-modal.active { display: flex; }
        .scanner-container { width: 100%; max-width: 400px; background: black; border-radius: 20px; overflow: hidden; position: relative; }
        #qr-reader { width: 100%; border: none; }
        .scanner-header { background: #ff7e5f; color: white; padding: 15px; text-align: center; font-weight: bold; }
        .close-scanner { position: absolute; top: 20px; right: 20px; background: #e74c3c; color: white; border: none; width: 40px; height: 40px; border-radius: 50%; font-size: 20px; cursor: pointer; z-index: 3001; }

        .driver-card { background: linear-gradient(135deg, #f8f9fa, #e9ecef); border-radius: 16px; padding: 20px; text-align: center; margin-bottom: 15px; }
        .driver-avatar { width: 70px; height: 70px; background: linear-gradient(135deg, #ff7e5f, #feb47b); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 12px; font-size: 30px; font-weight: bold; color: white; }
        .driver-name { font-size: 20px; font-weight: bold; color: #2c3e50; }
        .driver-id { color: #7f8c8d; font-size: 13px; margin: 5px 0; }
        .driver-rating { color: #f39c12; margin: 8px 0; font-size: 13px; }
        .vehicle-info { background: white; padding: 8px; border-radius: 10px; margin-top: 10px; font-size: 12px; color: #7f8c8d; }
        .status-badge { display: inline-block; padding: 4px 12px; border-radius: 20px; font-size: 11px; font-weight: bold; margin-top: 8px; }
        .status-waiting { background: #f39c12; color: white; }
        .status-riding { background: #2ecc71; color: white; animation: pulse 1s infinite; }
        @keyframes pulse { 0% { opacity: 1; } 50% { opacity: 0.7; } 100% { opacity: 1; } }

        .price-section { background: linear-gradient(135deg, #00b4d8, #0096c7); border-radius: 16px; padding: 15px; margin-bottom: 15px; }
        .price-row { display: flex; align-items: center; justify-content: space-between; gap: 15px; }
        .price-info { flex: 2; text-align: center; border-left: 1px solid rgba(255,255,255,0.3); padding-left: 15px; }
        .price-label { color: white; font-size: 13px; opacity: 0.9; margin-bottom: 4px; }
        .price-amount { color: white; font-size: 42px; font-weight: bold; line-height: 1.2; }
        .price-unit { font-size: 18px; font-weight: normal; }
        .trip-stats { flex: 1; text-align: center; }
        .stat-value { color: white; font-size: 22px; font-weight: bold; }
        .stat-label { color: white; font-size: 10px; opacity: 0.8; }

        .btn-share { width: 100%; padding: 12px; border: none; border-radius: 12px; font-size: 16px; cursor: pointer; margin-top: 10px; background: linear-gradient(135deg, #f39c12, #e67e22); color: white; margin-bottom: 10px; }
        .tracking-box { background: #e8f5e9; border-radius: 12px; padding: 12px; margin-top: 12px; text-align: center; border: 1px solid #4caf50; }
        .tracking-link { background: white; padding: 10px; border-radius: 8px; margin: 8px 0; word-break: break-all; font-size: 12px; border: 1px solid #ddd; }
        .tracking-link a { color: #2e7d32; text-decoration: none; }
        .whatsapp-share-btn { background: #25D366; color: white; border: none; padding: 8px 16px; border-radius: 25px; font-size: 13px; cursor: pointer; margin-top: 8px; }
        .footer-note { text-align: center; padding: 10px; font-size: 10px; color: #7f8c8d; border-top: 1px solid #eee; margin-top: 10px; }

        .completed-screen { text-align: center; padding: 30px 20px; }
        .completed-screen i { font-size: 60px; color: #2ecc71; margin-bottom: 15px; }
        .completed-screen h2 { color: #2ecc71; margin-bottom: 10px; font-size: 24px; }
        .completed-screen p { color: #7f8c8d; font-size: 14px; }
        .auto-close { font-size: 12px; color: #999; margin-top: 15px; }
        .countdown { font-size: 12px; color: #e74c3c; margin-top: 8px; font-weight: bold; }

        .profile-section { padding: 10px 0; }
        .profile-section .card { background: #f8f9fa; border-radius: 12px; padding: 15px; margin-bottom: 12px; }
        .profile-section .card h4 { color: #2c3e50; margin-bottom: 10px; font-size: 15px; }
        .stars { display: flex; justify-content: center; gap: 8px; font-size: 30px; cursor: pointer; margin: 10px 0; }
        .stars .star { color: #ddd; transition: 0.2s; }
        .stars .star.active { color: #f39c12; }
        .stars .star:active { transform: scale(1.2); }
        .rating-text { text-align: center; font-size: 14px; color: #2c3e50; margin-top: 5px; }
        .btn-rate { width: 100%; padding: 10px; background: linear-gradient(135deg, #f39c12, #e67e22); color: white; border: none; border-radius: 10px; font-size: 15px; font-weight: bold; cursor: pointer; margin-top: 10px; }
        .btn-rate:active { transform: scale(0.98); }

        .contact-buttons { display: flex; flex-direction: column; gap: 8px; }
        .contact-btn { display: flex; align-items: center; justify-content: center; gap: 10px; padding: 10px; border-radius: 12px; font-size: 13px; font-weight: bold; cursor: pointer; border: none; transition: transform 0.2s; }
        .contact-btn:active { transform: scale(0.98); }
        .contact-email { background: linear-gradient(135deg, #3498db, #2980b9); color: white; }
        .contact-whatsapp { background: linear-gradient(135deg, #25D366, #128C7E); color: white; }

        .notification-popup { position: fixed; top: 20px; left: 50%; transform: translateX(-50%); background: #2ecc71; color: white; padding: 10px 20px; border-radius: 10px; z-index: 9999; font-weight: bold; display: none; box-shadow: 0 4px 12px rgba(0,0,0,0.2); }
        .error-text { text-align: center; padding: 30px; color: #7f8c8d; }
        .error-text i { font-size: 48px; color: #e74c3c; margin-bottom: 15px; }
        .error-text h3 { color: #e74c3c; margin-bottom: 10px; }
        .btn-back { background: #3498db; color: white; border: none; padding: 12px 20px; border-radius: 12px; font-size: 16px; font-weight: bold; cursor: pointer; margin-top: 20px; width: 100%; }

        .price-estimate { background: linear-gradient(135deg, #00b4d8, #0096c7); border-radius: 12px; padding: 12px; margin-bottom: 15px; display: none; justify-content: space-around; align-items: center; color: white; }
        .price-estimate.visible { display: flex; }
        .price-estimate .amount { font-size: 28px; font-weight: bold; }
        .price-estimate .label { font-size: 11px; opacity: 0.8; }
        .price-estimate .detail { font-size: 12px; opacity: 0.9; }

        /* ===== CHAT STYLES ===== */
        .chat-btn { 
            background: linear-gradient(135deg, #6c5ce7, #a29bfe); 
            color: white; 
            border: none; 
            padding: 8px 16px; 
            border-radius: 20px; 
            font-size: 12px; 
            font-weight: bold; 
            cursor: pointer; 
            display: none;
            align-items: center;
            gap: 6px;
            margin: 4px auto;
            transition: transform 0.2s;
        }
        .chat-btn:active { transform: scale(0.95); }
        .chat-btn i { font-size: 14px; }

        .chat-modal { 
            position: fixed; 
            top: 0; 
            left: 0; 
            width: 100%; 
            height: 100%; 
            background: rgba(0,0,0,0.6); 
            z-index: 5000; 
            display: none; 
            align-items: center; 
            justify-content: center; 
        }
        .chat-modal.active { display: flex; }
        .chat-box { 
            background: white; 
            width: 95%; 
            max-width: 400px; 
            height: 80%; 
            max-height: 600px; 
            border-radius: 20px; 
            overflow: hidden; 
            display: flex; 
            flex-direction: column;
            box-shadow: 0 10px 40px rgba(0,0,0,0.4);
        }
        .chat-header { 
            background: linear-gradient(135deg, #6c5ce7, #a29bfe); 
            color: white; 
            padding: 12px 16px; 
            display: flex; 
            justify-content: space-between; 
            align-items: center;
            flex-shrink: 0;
        }
        .chat-header h3 { font-size: 15px; }
        .chat-header .close-chat { 
            background: rgba(255,255,255,0.2); 
            border: none; 
            color: white; 
            width: 30px; 
            height: 30px; 
            border-radius: 50%; 
            font-size: 16px; 
            cursor: pointer; 
        }
        .chat-messages { 
            flex: 1; 
            overflow-y: auto; 
            padding: 10px 12px; 
            background: #f8f9fa; 
            display: flex; 
            flex-direction: column;
            gap: 4px;
        }
        .chat-message { 
            max-width: 80%; 
            padding: 8px 12px; 
            border-radius: 12px; 
            font-size: 13px; 
            word-wrap: break-word;
            animation: msgIn 0.3s ease;
        }
        @keyframes msgIn { 0% { opacity: 0; transform: translateY(10px); } 100% { opacity: 1; transform: translateY(0); } }
        .chat-message.sent { 
            background: #6c5ce7; 
            color: white; 
            align-self: flex-end; 
            border-bottom-right-radius: 4px; 
        }
        .chat-message.received { 
            background: white; 
            color: #2c3e50; 
            align-self: flex-start; 
            border-bottom-left-radius: 4px; 
            border: 1px solid #eee;
        }
        .chat-message .msg-time { 
            font-size: 8px; 
            opacity: 0.6; 
            display: block; 
            margin-top: 2px; 
        }
        .chat-message.received .msg-time { color: #999; }
        .chat-message.sent .msg-time { color: rgba(255,255,255,0.6); }
        .chat-input-area { 
            display: flex; 
            padding: 8px 12px; 
            gap: 8px; 
            border-top: 1px solid #eee; 
            background: white;
            flex-shrink: 0;
        }
        .chat-input-area input { 
            flex: 1; 
            padding: 8px 12px; 
            border: 1px solid #ddd; 
            border-radius: 20px; 
            font-size: 13px; 
            outline: none; 
        }
        .chat-input-area input:focus { border-color: #6c5ce7; }
        .chat-input-area button { 
            background: #6c5ce7; 
            color: white; 
            border: none; 
            padding: 8px 16px; 
            border-radius: 20px; 
            font-size: 13px; 
            cursor: pointer; 
            font-weight: bold;
        }
        .chat-input-area button:active { transform: scale(0.95); }
        .chat-empty { 
            text-align: center; 
            color: #999; 
            font-size: 13px; 
            padding: 30px 0; 
        }

        /* New message notification */
        .chat-notif-badge {
            display: none;
            position: absolute;
            top: -4px;
            right: -4px;
            background: #e74c3c;
            color: white;
            border-radius: 50%;
            width: 18px;
            height: 18px;
            font-size: 10px;
            font-weight: bold;
            align-items: center;
            justify-content: center;
        }
    </style>
</head>
<body>
    <div class="container" id="app">
        <div id="notificationPopup" class="notification-popup">✅ Succès</div>

        <!-- HOME PAGE -->
        <div id="homePage">
            <div class="header">
                <div class="logo-icon">🏍️</div>
                <div class="logo-text">BanaMoto</div>
                <div class="subtitle">Commandez un trajet • Infos conducteur</div>
            </div>
            <div class="content">

                <!-- Map -->
                <div class="map-container">
                    <div id="miniMap"></div>
                </div>

                <!-- ETA Box -->
                <div class="eta-box" id="etaBox">
                    <div class="eta-item">
                        <div class="eta-icon">📍</div>
                        <div class="eta-value" id="driverDistance">0.0</div>
                        <div class="eta-label">km</div>
                    </div>
                    <div class="eta-divider"></div>
                    <div class="eta-item">
                        <div class="eta-icon">⏱️</div>
                        <div class="eta-value" id="driverEta">0</div>
                        <div class="eta-label">min</div>
                    </div>
                </div>

                <!-- REQUEST SECTION -->
                <div id="requestSection" class="request-section">
                    <div id="requestForm">
                        <div class="form-group">
                            <label>📍 Point de départ</label>
                            <input type="text" id="pickupInput" placeholder="Entrez votre position" value="Ma position">
                            <button class="btn-location" id="useCurrentLocationBtn"><i class="fas fa-location-dot"></i> Utiliser ma position</button>
                        </div>
                        <button class="btn-request" id="requestBtn">🚀 Demander un trajet</button>
                    </div>

                    <div id="searchingView" class="searching-status hidden">
                        <div class="spinner"></div>
                        <div class="status-text">🔍 Recherche d'un conducteur...</div>
                        <button class="btn-cancel" id="cancelSearchBtn">Annuler</button>
                    </div>

                    <div id="driverFoundView" class="driver-found-info hidden">
                        <div class="mini-avatar" id="foundDriverAvatar">C</div>
                        <div class="mini-name" id="foundDriverName">Conducteur</div>
                        <div class="mini-rating" id="foundDriverRating"><i class="fas fa-star"></i> 4.8</div>
                        <div style="font-size:11px; color:#555; margin:4px 0;">
                            <span id="foundPickup">📍 Point de départ</span>
                        </div>
                        <button class="btn-mini btn-mini-accept" id="startTripBtn">🟢 Démarrer le trajet</button>
                        <button class="btn-mini btn-mini-danger" id="cancelRideBtn">❌ Annuler</button>
                    </div>
                </div>

                <!-- CHAT BUTTON -->
                <button class="chat-btn" id="openChatBtn">
                    <i class="fas fa-comment-dots"></i> 💬 Chat avec le conducteur
                    <span class="chat-notif-badge" id="chatNotifBadge">0</span>
                </button>

                <button class="support-btn" id="supportBtn">
                    <i class="fas fa-headset"></i> 📞 Contacter le support
                </button>

                <!-- QR Scanner -->
                <div class="scanner-section">
                    <div class="qr-icon"><i class="fas fa-qrcode"></i></div>
                    <button class="btn-scan" id="scanBtn"><i class="fas fa-camera"></i> Scanner un QR Code</button>
                    <div class="manual-input">
                        <input type="text" id="driverNumberInput" placeholder="Ou entrez le n° conducteur (ex: 001)">
                        <button id="manualSubmitBtn"><i class="fas fa-search"></i></button>
                    </div>
                </div>

            </div>
        </div>

        <!-- DRIVER INFO PAGE -->
        <div id="driverPage" class="hidden">
            <div class="header">
                <div class="logo-icon">🏍️</div>
                <div class="logo-text">BanaMoto</div>
                <div class="subtitle">Informations du conducteur</div>
            </div>
            <div class="content">
                <div class="driver-card">
                    <div class="driver-avatar" id="driverAvatar">?</div>
                    <div class="driver-name" id="driverName">Chargement...</div>
                    <div class="driver-id" id="driverId">---</div>
                    <div class="driver-rating" id="driverRating"><i class="fas fa-star"></i> <span id="ratingValue">0.0</span></div>
                    <div class="vehicle-info" id="vehicleInfo"><i class="fas fa-motorcycle"></i> Chargement...</div>
                    <div><span class="status-badge" id="driverStatusBadge">En attente</span></div>
                </div>

                <div class="price-section">
                    <div class="price-row">
                        <div class="price-info">
                            <div class="price-label">💰 Montant</div>
                            <div class="price-amount"><span id="priceAmount">0.00</span> <span class="price-unit">TND</span></div>
                        </div>
                        <div class="trip-stats">
                            <div class="stat-value" id="tripDistance">0.0</div>
                            <div class="stat-label">km</div>
                            <div class="stat-value" id="tripDuration" style="font-size: 20px; margin-top: 5px;">0</div>
                            <div class="stat-label">min</div>
                        </div>
                    </div>
                </div>

                <button class="btn-share" id="shareLocationBtn"><i class="fas fa-share-alt"></i> Partager la position avec la famille</button>

                <div id="trackingBox" class="tracking-box hidden">
                    <i class="fas fa-link" style="color: #2e7d32;"></i>
                    <p style="margin: 5px 0; font-weight: bold;">Lien de suivi :</p>
                    <div class="tracking-link" id="trackingLink"></div>
                    <p class="expiry-note">⏰ Lien valable 15 minutes</p>
                    <button id="whatsappShareBtn" class="whatsapp-share-btn"><i class="fab fa-whatsapp"></i> Partager sur WhatsApp</button>
                </div>

                <div class="footer-note"><i class="fas fa-shield-alt"></i> Cette page se fermera automatiquement 10s après la fin du trajet</div>
            </div>
        </div>

        <!-- COMPLETED PAGE -->
        <div id="completedPage" class="hidden">
            <div class="header">
                <div class="logo-icon">🏍️</div>
                <div class="logo-text">BanaMoto</div>
            </div>
            <div class="content">
                <div class="completed-screen">
                    <i class="fas fa-check-circle"></i>
                    <h2>✅ Trajet terminé</h2>
                    <p>Merci d'avoir utilisé BanaMoto</p>
                    <div class="price-section" style="margin-top: 15px; padding: 15px;">
                        <div class="price-row">
                            <div class="price-info">
                                <div class="price-label">Montant</div>
                                <div class="price-amount" style="font-size: 42px;"><span id="finalPriceAmount">0.00</span> <span class="price-unit">TND</span></div>
                            </div>
                            <div class="trip-stats">
                                <div class="stat-value" id="finalTripDistance">0.0</div>
                                <div class="stat-label">km</div>
                                <div class="stat-value" id="finalTripDuration" style="font-size: 20px; margin-top: 5px;">0</div>
                                <div class="stat-label">min</div>
                            </div>
                        </div>
                    </div>
                    <p class="auto-close">Fermeture dans 10 secondes...</p>
                    <div class="countdown" id="countdownTimer">10</div>
                </div>
            </div>
        </div>

        <!-- PROFILE PAGE -->
        <div id="profilePage" class="hidden">
            <div class="header">
                <div class="logo-icon">⭐</div>
                <div class="logo-text">BanaMoto</div>
                <div class="subtitle">Profil & Support</div>
            </div>
            <div class="content profile-section">
                <div class="card">
                    <h4>⭐ Évaluer le conducteur</h4>
                    <p style="font-size:13px; color:#555; margin-bottom:5px;">Entrez le numéro du conducteur à évaluer :</p>
                    <div style="display:flex; gap:10px; margin-bottom:10px;">
                        <input type="text" id="ratingDriverInput" placeholder="Ex: 001" style="flex:1; padding:10px; border:1px solid #ddd; border-radius:8px; text-align:center;">
                        <button id="loadDriverForRatingBtn" style="background:#3498db; color:white; border:none; padding:10px 16px; border-radius:8px; cursor:pointer;"><i class="fas fa-search"></i></button>
                    </div>
                    <div id="ratingDriverInfo" style="text-align:center; margin-bottom:10px; display:none;">
                        <span id="ratingDriverName" style="font-weight:bold;"></span>
                        <span id="ratingDriverId" style="color:#7f8c8d; font-size:12px; display:block;"></span>
                    </div>
                    <div class="stars" id="starContainer">
                        <span class="star" data-value="1">★</span>
                        <span class="star" data-value="2">★</span>
                        <span class="star" data-value="3">★</span>
                        <span class="star" data-value="4">★</span>
                        <span class="star" data-value="5">★</span>
                    </div>
                    <div class="rating-text" id="ratingText">Sélectionnez une note</div>
                    <button class="btn-rate" id="submitRatingBtn">📤 Envoyer l'évaluation</button>
                </div>

                <div class="card">
                    <h4>📞 Service Client</h4>
                    <div class="contact-buttons">
                        <button class="contact-btn contact-email" id="emailBtn"><i class="fas fa-envelope"></i> support@banamoto.com</button>
                        <button class="contact-btn contact-whatsapp" id="whatsappBtn"><i class="fab fa-whatsapp"></i> Contactez-nous sur WhatsApp</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- ERROR PAGE -->
        <div id="errorPage" class="hidden">
            <div class="header">
                <div class="logo-icon">⚠️</div>
                <div class="logo-text">BanaMoto</div>
            </div>
            <div class="content">
                <div class="error-text">
                    <i class="fas fa-exclamation-triangle"></i>
                    <h3>⚠️ Conducteur introuvable</h3>
                    <p id="errorMessage">Le numéro saisi est incorrect</p>
                    <button class="btn-back" id="backBtn"><i class="fas fa-arrow-right"></i> Retour</button>
                </div>
            </div>
        </div>

        <!-- BOTTOM NAV -->
        <div class="bottom-nav">
            <button class="active" data-page="home"><i class="fas fa-home"></i> Accueil</button>
            <button data-page="profile"><i class="fas fa-user"></i> Profil</button>
        </div>
    </div>

    <!-- SCANNER MODAL -->
    <div id="scannerModal" class="scanner-modal">
        <button class="close-scanner" id="closeScannerBtn">✕</button>
        <div class="scanner-container">
            <div class="scanner-header"><i class="fas fa-qrcode"></i> Scanner un QR Code</div>
            <div id="qr-reader"></div>
        </div>
    </div>

    <!-- ===== CHAT MODAL ===== -->
    <div class="chat-modal" id="chatModal">
        <div class="chat-box">
            <div class="chat-header">
                <h3><i class="fas fa-comment-dots"></i> 💬 Chat avec le conducteur</h3>
                <button class="close-chat" id="closeChatBtn">✕</button>
            </div>
            <div class="chat-messages" id="chatMessages">
                <div class="chat-empty">📭 Pas encore de messages</div>
            </div>
            <div class="chat-input-area">
                <input type="text" id="chatInput" placeholder="Écrivez un message..." maxlength="200">
                <button id="sendChatBtn"><i class="fas fa-paper-plane"></i></button>
            </div>
        </div>
    </div>

    <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
    <script src="https://unpkg.com/leaflet-routing-machine@3.2.12/dist/leaflet-routing-machine.js"></script>
    <link rel="stylesheet" href="https://unpkg.com/leaflet-routing-machine@3.2.12/dist/leaflet-routing-machine.css" />

    <script>
        // ============================================================
        // FIREBASE - WITH AUTH
        // ============================================================
        const firebaseConfig = {
            apiKey: "AIzaSyDCOLhw0zzNJpmQqKSE8k4aIm-FHJPo2-I",
            authDomain: "beb-el-khadra.firebaseapp.com",
            databaseURL: "https://beb-el-khadra-default-rtdb.firebaseio.com",
            projectId: "beb-el-khadra",
            storageBucket: "beb-el-khadra.firebasestorage.app",
            messagingSenderId: "965904641582",
            appId: "1:965904641582:web:2654c8a36a40cd872d39bf"
        };
        
        firebase.initializeApp(firebaseConfig);
        const auth = firebase.auth();
        const database = firebase.database();

        // ============================================================
        // ANONYMOUS AUTH
        // ============================================================
        let currentUserId = null;
        let currentUserRef = null;

        function initAuth() {
            return new Promise((resolve) => {
                auth.onAuthStateChanged((user) => {
                    if (user) {
                        currentUserId = user.uid;
                        currentUserRef = user;
                        console.log("✅ Authenticated user:", user.uid);
                        resolve(user);
                    } else {
                        auth.signInAnonymously().then((result) => {
                            currentUserId = result.user.uid;
                            currentUserRef = result.user;
                            console.log("✅ Anonymous auth successful:", currentUserId);
                            resolve(result.user);
                        }).catch((err) => {
                            console.error("❌ Auth error:", err);
                            currentUserId = 'anon_' + Date.now() + '_' + Math.random().toString(36).substr(2, 8);
                            console.log("⚠️ Using fallback ID:", currentUserId);
                            resolve(null);
                        });
                    }
                });
            });
        }

        // ============================================================
        // PRICING
        // ============================================================
        const BASE_PRICE = 3.00;
        const PRICE_PER_KM = 1.00;
        const PRICE_PER_MIN = 0.500;
        const FREE_KM = 1.00;

        // ============================================================
        // DOM ELEMENTS
        // ============================================================
        const notifPopup = document.getElementById('notificationPopup');
        const homePage = document.getElementById('homePage');
        const driverPage = document.getElementById('driverPage');
        const completedPage = document.getElementById('completedPage');
        const profilePage = document.getElementById('profilePage');
        const errorPage = document.getElementById('errorPage');
        const navButtons = document.querySelectorAll('.bottom-nav button');

        const pickupInput = document.getElementById('pickupInput');
        const requestBtn = document.getElementById('requestBtn');
        const useCurrentLocationBtn = document.getElementById('useCurrentLocationBtn');
        const cancelSearchBtn = document.getElementById('cancelSearchBtn');
        const cancelRideBtn = document.getElementById('cancelRideBtn');
        const startTripBtn = document.getElementById('startTripBtn');
        const requestForm = document.getElementById('requestForm');
        const searchingView = document.getElementById('searchingView');
        const driverFoundView = document.getElementById('driverFoundView');
        const foundDriverAvatar = document.getElementById('foundDriverAvatar');
        const foundDriverName = document.getElementById('foundDriverName');
        const foundDriverRating = document.getElementById('foundDriverRating');
        const foundPickup = document.getElementById('foundPickup');
        const driverDistance = document.getElementById('driverDistance');
        const driverEta = document.getElementById('driverEta');

        const driverAvatar = document.getElementById('driverAvatar');
        const driverName = document.getElementById('driverName');
        const driverIdEl = document.getElementById('driverId');
        const ratingValue = document.getElementById('ratingValue');
        const vehicleInfo = document.getElementById('vehicleInfo');
        const driverStatusBadge = document.getElementById('driverStatusBadge');
        const priceAmount = document.getElementById('priceAmount');
        const tripDistance = document.getElementById('tripDistance');
        const tripDuration = document.getElementById('tripDuration');
        const shareLocationBtn = document.getElementById('shareLocationBtn');
        const trackingBox = document.getElementById('trackingBox');
        const trackingLink = document.getElementById('trackingLink');
        const whatsappShareBtn = document.getElementById('whatsappShareBtn');

        const finalPriceAmount = document.getElementById('finalPriceAmount');
        const finalTripDistance = document.getElementById('finalTripDistance');
        const finalTripDuration = document.getElementById('finalTripDuration');
        const countdownTimer = document.getElementById('countdownTimer');

        const ratingDriverInput = document.getElementById('ratingDriverInput');
        const loadDriverForRatingBtn = document.getElementById('loadDriverForRatingBtn');
        const ratingDriverInfo = document.getElementById('ratingDriverInfo');
        const ratingDriverName = document.getElementById('ratingDriverName');
        const ratingDriverId = document.getElementById('ratingDriverId');
        const starContainer = document.getElementById('starContainer');
        const ratingText = document.getElementById('ratingText');
        const submitRatingBtn = document.getElementById('submitRatingBtn');
        const emailBtn = document.getElementById('emailBtn');
        const whatsappBtn = document.getElementById('whatsappBtn');

        const errorMessage = document.getElementById('errorMessage');
        const backBtn = document.getElementById('backBtn');
        const scanBtn = document.getElementById('scanBtn');
        const closeScannerBtn = document.getElementById('closeScannerBtn');
        const scannerModal = document.getElementById('scannerModal');
        const manualSubmitBtn = document.getElementById('manualSubmitBtn');
        const driverNumberInput = document.getElementById('driverNumberInput');

        // ===== CHAT DOM =====
        const chatModal = document.getElementById('chatModal');
        const openChatBtn = document.getElementById('openChatBtn');
        const closeChatBtn = document.getElementById('closeChatBtn');
        const chatMessages = document.getElementById('chatMessages');
        const chatInput = document.getElementById('chatInput');
        const sendChatBtn = document.getElementById('sendChatBtn');
        const chatNotifBadge = document.getElementById('chatNotifBadge');

        // ============================================================
        // SUPPORT BUTTON
        // ============================================================
        const SUPPORT_PHONE = "25123456";

        document.getElementById('supportBtn').addEventListener('click', function() {
            window.location.href = `tel:+216${SUPPORT_PHONE}`;
            showNotif(`📞 Appel du support: +216 ${SUPPORT_PHONE}`);
        });

        // ============================================================
        // NAVIGATION
        // ============================================================
        function showPage(pageName) {
            homePage.classList.add('hidden');
            driverPage.classList.add('hidden');
            completedPage.classList.add('hidden');
            profilePage.classList.add('hidden');
            errorPage.classList.add('hidden');

            if (pageName === 'home') homePage.classList.remove('hidden');
            else if (pageName === 'driver') driverPage.classList.remove('hidden');
            else if (pageName === 'completed') completedPage.classList.remove('hidden');
            else if (pageName === 'profile') profilePage.classList.remove('hidden');
            else if (pageName === 'error') errorPage.classList.remove('hidden');

            navButtons.forEach(btn => {
                btn.classList.toggle('active', btn.dataset.page === pageName);
            });
        }

        navButtons.forEach(btn => {
            btn.addEventListener('click', function() {
                const page = this.dataset.page;
                if (page === 'profile') showPage('profile');
                else if (page === 'home') showPage('home');
            });
        });

        // ============================================================
        // MAP
        // ============================================================
        let map = null;
        let pickupMarker = null;
        let driverMarker = null;

        function initMap() {
            const tunis = [36.8065, 10.1815];

            map = L.map('miniMap', {
                zoomControl: true,
                attributionControl: true
            }).setView(tunis, 13);

            L.tileLayer('https://{s}.tile.openstreetmap.fr/osmfr/{z}/{x}/{y}.png', {
                attribution: '© OpenStreetMap France',
                maxZoom: 19,
            }).addTo(map);

            map.attributionControl.setPrefix('BanaMoto - Carte © OpenStreetMap');

            window.leafletMap = map;
            console.log("✅ Carte prête !");
        }

        function updateMap() {
            if (!map) return;

            if (pickupMarker) { map.removeLayer(pickupMarker);
                pickupMarker = null; }
            if (driverMarker) { map.removeLayer(driverMarker);
                driverMarker = null; }

            if (window.customerLat && window.customerLng) {
                pickupMarker = L.marker([window.customerLat, window.customerLng], {
                    icon: L.divIcon({
                        html: '📍',
                        iconSize: [30, 30],
                        className: 'custom-marker'
                    })
                }).addTo(map).bindPopup('🚩 Point de départ');
                map.setView([window.customerLat, window.customerLng], 14);
            }

            setTimeout(() => {
                if (map) map.invalidateSize();
            }, 200);
        }

        function updateDriverOnMap(driverLat, driverLng) {
            if (!map) return;

            if (driverMarker) { map.removeLayer(driverMarker);
                driverMarker = null; }

            if (driverLat && driverLng) {
                driverMarker = L.marker([driverLat, driverLng], {
                    icon: L.divIcon({
                        html: '🏍️',
                        iconSize: [30, 30],
                        className: 'custom-marker'
                    })
                }).addTo(map).bindPopup('🚗 Conducteur en route');

                if (window.customerLat && window.customerLng) {
                    const bounds = L.latLngBounds([
                        [window.customerLat, window.customerLng],
                        [driverLat, driverLng]
                    ]);
                    map.fitBounds(bounds, { padding: [50, 50] });
                }
            }
        }

        // ============================================================
        // USE CURRENT LOCATION
        // ============================================================
        useCurrentLocationBtn.addEventListener('click', function() {
            if (navigator.geolocation) {
                navigator.geolocation.getCurrentPosition(
                    function(pos) {
                        window.customerLat = pos.coords.latitude;
                        window.customerLng = pos.coords.longitude;
                        pickupInput.value = '📍 Ma position';
                        updateMap();
                        showNotif('✅ Position obtenue');
                    },
                    function() { showNotif('⚠️ Impossible d\'obtenir votre position', true); }, { enableHighAccuracy: true,
                        timeout: 10000 }
                );
            }
        });

        // ============================================================
        // SHOW NOTIFICATION
        // ============================================================
        function showNotif(msg, isError = false) {
            notifPopup.textContent = msg;
            notifPopup.style.background = isError ? '#e74c3c' : '#2ecc71';
            notifPopup.style.display = 'block';
            clearTimeout(notifPopup._timeout);
            notifPopup._timeout = setTimeout(() => { notifPopup.style.display = 'none'; }, 3000);
        }

        // ============================================================
        // CALCULATE DISTANCE
        // ============================================================
        function calcDistance(lat1, lon1, lat2, lon2) {
            const R = 6371;
            const dLat = (lat2 - lat1) * Math.PI / 180;
            const dLon = (lon2 - lon1) * Math.PI / 180;
            const a = Math.sin(dLat / 2) * Math.sin(dLat / 2) +
                Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
                Math.sin(dLon / 2) * Math.sin(dLon / 2);
            const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
            return R * c;
        }

        // ============================================================
        // UNIFIED BROADCAST MODEL - NO AUTO-ASSIGN
        // ============================================================
        let currentCustomerId = 'client_' + Math.random().toString(36).substr(2, 6);
        let currentRequestId = null;
        let currentDriverId = null;
        let requestListener = null;
        let liveListenerRef = null;
        let countdownInterval = null;
        let autoCloseTimeout = null;
        let currentDriverIdOriginal = null;
        let currentDriverNumber = null;
        let finalPrice = 0;
        let finalDistance = 0;
        let finalDurationMinutes = 0;
        let currentTrackingId = null;
        let currentTrackingUrl = null;
        let html5QrCode = null;
        let scannerStarted = false;
        let etaInterval = null;

        // Chat variables
        let chatRoomId = null;
        let chatListener = null;
        let unreadCount = 0;

        // ============================================================
        // REQUEST RIDE (BROADCAST - NO AUTO-ASSIGN)
        // ============================================================
        requestBtn.addEventListener('click', function() {
            const pickup = pickupInput.value.trim();
            if (!pickup) { showNotif('⚠️ Veuillez entrer le point de départ', true); return; }

            if (!window.customerLat || !window.customerLng) {
                if (navigator.geolocation) {
                    navigator.geolocation.getCurrentPosition(
                        function(pos) {
                            window.customerLat = pos.coords.latitude;
                            window.customerLng = pos.coords.longitude;
                            createRideRequest(pickup);
                        },
                        function() { showNotif('⚠️ Impossible d\'obtenir votre position', true); }, { enableHighAccuracy: true,
                            timeout: 10000 }
                    );
                    return;
                }
            }
            createRideRequest(pickup);
        });

        function createRideRequest(pickup) {
            requestBtn.disabled = true;
            requestBtn.innerHTML = '<i class="fas fa-spinner fa-spin"></i> En cours...';

            const requestData = {
                customerId: currentUserId || currentCustomerId,
                customerName: 'Client',
                pickup: pickup,
                pickupLat: window.customerLat || 36.8065,
                pickupLng: window.customerLng || 10.1815,
                status: 'pending',
                createdAt: new Date().toISOString(),
                driverId: null,
                startedAt: null,
                completedAt: null
            };

            const newRef = database.ref('ride-requests').push();
            newRef.set(requestData).then(() => {
                currentRequestId = newRef.key;
                showNotif('🔍 Recherche d\'un conducteur...');
                requestForm.classList.add('hidden');
                searchingView.classList.remove('hidden');
                listenForDriverAcceptance(currentRequestId);
            }).catch(() => {
                showNotif('❌ Erreur, veuillez réessayer', true);
                requestBtn.disabled = false;
                requestBtn.innerHTML = '🚀 Demander un trajet';
            });
        }

        // ============================================================
        // LISTEN FOR DRIVER ACCEPTANCE
        // ============================================================
        function listenForDriverAcceptance(requestId) {
            if (requestListener) requestListener.off();
            requestListener = database.ref('ride-requests/' + requestId);
            requestListener.on('value', function(snapshot) {
                const request = snapshot.val();
                if (!request) return;

                console.log("📡 Request update:", request.status, "Driver:", request.driverId);

                if (request.status === 'accepted' && request.driverId) {
                    currentDriverId = request.driverId;
                    console.log("✅ Driver accepted! ID:", currentDriverId);
                    showDriverFound(request);
                    
                    // Set up chat room
                    setupChatRoom(requestId, request.driverId);
                    
                    if (etaInterval) clearInterval(etaInterval);
                    updateETA();
                    etaInterval = setInterval(updateETA, 3000);
                    
                } else if (request.status === 'started') {
                    if (currentDriverId) loadDriver(currentDriverId.replace('driver_', ''));
                } else if (request.status === 'cancelled') {
                    cancelRequest();
                } else if (request.status === 'completed') {
                    showCompleted();
                } else if (request.status === 'pending') {
                    // Still waiting
                }
            });
        }

        // ============================================================
        // UPDATE ETA
        // ============================================================
        function updateETA() {
            if (currentDriverId && window.customerLat && window.customerLng) {
                database.ref('live-drivers/' + currentDriverId).once('value').then(function(snapshot) {
                    const driver = snapshot.val();
                    if (driver && driver.latitude && driver.longitude) {
                        const dist = calcDistance(
                            driver.latitude, driver.longitude,
                            window.customerLat, window.customerLng
                        );
                        const etaMinutes = Math.ceil(dist / 0.6);
                        driverDistance.textContent = dist.toFixed(1);
                        driverEta.textContent = etaMinutes;
                        updateDriverOnMap(driver.latitude, driver.longitude);
                        if (dist < 0.1) {
                            driverEta.textContent = "Arrivé";
                        }
                    }
                });
            }
        }

        // ============================================================
        // SHOW DRIVER FOUND
        // ============================================================
        function showDriverFound(request) {
            searchingView.classList.add('hidden');
            driverFoundView.classList.remove('hidden');

            database.ref('drivers/' + request.driverId).once('value').then(function(snapshot) {
                const driver = snapshot.val();
                if (driver) {
                    foundDriverAvatar.textContent = driver.name ? driver.name.charAt(0) : 'C';
                    foundDriverName.textContent = driver.name || 'Conducteur';
                    foundDriverRating.innerHTML = '<i class="fas fa-star"></i> ' + (driver.rating || '4.8');
                }
            });

            foundPickup.textContent = '📍 ' + request.pickup;
        }

        // ============================================================
        // CANCEL REQUEST
        // ============================================================
        function cancelRequest() {
            if (currentRequestId) {
                database.ref('ride-requests/' + currentRequestId).update({
                    status: 'cancelled',
                    cancelledAt: new Date().toISOString()
                });
                if (requestListener) { requestListener.off();
                    requestListener = null; }
            }
            resetRequestUI();
            showNotif('❌ Demande annulée');
            if (etaInterval) clearInterval(etaInterval);
            closeChatRoom();
        }

        function resetRequestUI() {
            currentRequestId = null;
            currentDriverId = null;
            requestForm.classList.remove('hidden');
            searchingView.classList.add('hidden');
            driverFoundView.classList.add('hidden');
            requestBtn.disabled = false;
            requestBtn.innerHTML = '🚀 Demander un trajet';
            if (etaInterval) clearInterval(etaInterval);
            driverDistance.textContent = "?";
            driverEta.textContent = "...";
        }

        cancelSearchBtn.addEventListener('click', cancelRequest);
        cancelRideBtn.addEventListener('click', cancelRequest);

        // ============================================================
        // START TRIP
        // ============================================================
        startTripBtn.addEventListener('click', function() {
            if (currentRequestId) {
                database.ref('ride-requests/' + currentRequestId).update({
                    status: 'started',
                    startedAt: new Date().toISOString()
                });
                if (currentDriverId) {
                    database.ref('drivers/' + currentDriverId).update({
                        onTrip: true,
                        status: 'riding'
                    });
                }
                showNotif('🟢 Le trajet a commencé !');
                if (currentDriverId) {
                    showPage('home');
                    loadDriver(currentDriverId.replace('driver_', ''));
                }
                if (etaInterval) clearInterval(etaInterval);
            }
        });

        function showCompleted() {
            resetRequestUI();
            showNotif('✅ Trajet terminé !');
            if (etaInterval) clearInterval(etaInterval);
            closeChatRoom();
        }

        // ============================================================
        // LOAD DRIVER
        // ============================================================
        function loadDriver(driverNumber) {
            const driverId = 'driver_' + driverNumber;
            currentDriverIdOriginal = driverId;
            currentDriverNumber = driverNumber;

            if (autoCloseTimeout) clearTimeout(autoCloseTimeout);
            if (countdownInterval) clearInterval(countdownInterval);
            if (liveListenerRef) { liveListenerRef.off();
                liveListenerRef = null; }

            showPage('driver');

            database.ref('drivers/' + driverId).once('value').then(function(snapshot) {
                const data = snapshot.val();
                if (!data) {
                    errorMessage.textContent = 'Le numéro ' + driverNumber + ' est introuvable';
                    showPage('error');
                    return;
                }

                driverName.textContent = data.name || 'Conducteur ' + driverNumber;
                driverIdEl.textContent = 'N°: ' + driverNumber;
                driverAvatar.textContent = data.name ? data.name.charAt(0) : driverNumber.charAt(0);
                ratingValue.textContent = data.rating || '4.5';
                vehicleInfo.innerHTML = '<i class="fas fa-motorcycle"></i> ' + (data.vehicle || 'Moto');

                if (data.status === 'riding') {
                    driverStatusBadge.textContent = '⚠️ En trajet';
                    driverStatusBadge.className = 'status-badge status-riding';
                } else if (data.status === 'online' || data.status === 'available') {
                    driverStatusBadge.textContent = '🟢 En attente';
                    driverStatusBadge.className = 'status-badge status-waiting';
                } else {
                    driverStatusBadge.textContent = '⚫ Indisponible';
                    driverStatusBadge.className = 'status-badge';
                    driverStatusBadge.style.background = '#95a5a6';
                }

                listenLiveDriver(driverId);
            });
        }

        function listenLiveDriver(driverId) {
            if (liveListenerRef) liveListenerRef.off();
            liveListenerRef = database.ref('live-drivers/' + driverId);
            liveListenerRef.on('value', function(snapshot) {
                const live = snapshot.val();
                if (!live) return;

                if (live.price !== undefined) {
                    priceAmount.textContent = live.price.toFixed(2);
                    finalPrice = live.price;
                }
                if (live.distance !== undefined) {
                    tripDistance.textContent = live.distance.toFixed(1);
                    finalDistance = live.distance;
                }
                if (live.duration !== undefined) {
                    tripDuration.textContent = Math.ceil(live.duration / 60);
                    finalDurationMinutes = Math.ceil(live.duration / 60);
                }

                if (live.status === 'completed') {
                    showCompletedAndClose(finalPrice, finalDistance, finalDurationMinutes);
                }
            });
        }

        // ============================================================
        // COMPLETED
        // ============================================================
        function showCompletedAndClose(price, distance, duration) {
            if (autoCloseTimeout) clearTimeout(autoCloseTimeout);
            if (countdownInterval) clearInterval(countdownInterval);
            if (liveListenerRef) { liveListenerRef.off();
                liveListenerRef = null; }

            showPage('completed');
            finalPriceAmount.textContent = price.toFixed(2);
            finalTripDistance.textContent = (distance || 0).toFixed(1);
            finalTripDuration.textContent = duration || 0;

            let sec = 10;
            countdownTimer.textContent = sec;
            countdownInterval = setInterval(() => {
                sec--;
                countdownTimer.textContent = sec;
                if (sec <= 0) {
                    clearInterval(countdownInterval);
                    resetToHome();
                }
            }, 1000);
        }

        backBtn.addEventListener('click', resetToHome);

        function resetToHome() {
            if (autoCloseTimeout) clearTimeout(autoCloseTimeout);
            if (countdownInterval) clearInterval(countdownInterval);
            if (liveListenerRef) { liveListenerRef.off();
                liveListenerRef = null; }
            if (etaInterval) clearInterval(etaInterval);

            showPage('home');
            currentDriverIdOriginal = null;
            currentDriverNumber = null;
            driverNumberInput.value = '';
            priceAmount.textContent = '0.00';
            tripDistance.textContent = '0.0';
            tripDuration.textContent = '0';
            trackingBox.classList.add('hidden');
            resetRequestUI();
            closeChatRoom();
        }

        // ============================================================
        // TRACKING LINK
        // ============================================================
        shareLocationBtn.addEventListener('click', function() {
            if (!currentDriverIdOriginal) {
                alert("Aucun trajet actif");
                return;
            }

            const trackingId = 'track_' + Date.now() + '_' + Math.random().toString(36).substr(2, 8);
            currentTrackingId = trackingId;
            const expiry = Date.now() + (15 * 60 * 1000);

            database.ref('drivers/' + currentDriverIdOriginal).once('value').then(function(snapshot) {
                const data = snapshot.val();
                const name = data?.name || 'Conducteur';

                database.ref('live-tracking/' + trackingId).set({
                    driverId: currentDriverIdOriginal,
                    driverNumber: currentDriverNumber,
                    driverName: name,
                    createdAt: new Date().toISOString(),
                    expiresAt: new Date(expiry).toISOString(),
                    isActive: true
                });

                const url = window.location.href.split('?')[0].split('#')[0];
                const trackingUrl = url.replace('passenger.html', 'tracking.html') + '?track=' + trackingId;
                currentTrackingUrl = trackingUrl;

                trackingBox.classList.remove('hidden');
                trackingLink.innerHTML = '<a href="' + trackingUrl + '" target="_blank">' + trackingUrl + '</a>';
                whatsappShareBtn.onclick = function() {
                    window.open('https://wa.me/?text=' + encodeURIComponent(
                        'Suivez mon trajet en direct (valable 15 min): ' + trackingUrl), '_blank');
                };

                database.ref('live-drivers/' + currentDriverIdOriginal).on('value', function(snap) {
                    const live = snap.val();
                    if (live && currentTrackingId) {
                        database.ref('live-tracking/' + currentTrackingId).update({
                            driverLat: live.latitude,
                            driverLng: live.longitude,
                            lastUpdate: new Date().toISOString(),
                            status: live.status,
                            price: live.price,
                            distance: live.distance,
                            duration: live.duration
                        });
                    }
                });
            });
        });

        // ============================================================
        // QR SCANNER
        // ============================================================
        scanBtn.addEventListener('click', startScanner);
        closeScannerBtn.addEventListener('click', stopScanner);

        async function startScanner() {
            scannerModal.classList.add('active');
            if (scannerStarted) return;

            html5QrCode = new Html5Qrcode("qr-reader");
            const onSuccess = (decodedText) => {
                stopScanner();
                let num = null;
                if (decodedText.includes('?id=')) {
                    const m = decodedText.match(/[?&]id=([^&]+)/);
                    if (m && m[1]) num = m[1];
                } else {
                    const m = decodedText.match(/(\d+)$/);
                    if (m) num = m[1];
                }
                if (num) { loadDriver(num);
                    showPage('driver'); } else alert("QR Code invalide");
            };
            const config = { fps: 10, qrbox: { width: 250, height: 250 } };
            try {
                await html5QrCode.start({ facingMode: "environment" }, config, onSuccess);
                scannerStarted = true;
            } catch (err) {
                alert("Erreur caméra");
                stopScanner();
            }
        }

        function stopScanner() {
            if (html5QrCode && html5QrCode.isScanning) {
                html5QrCode.stop().then(() => { scannerStarted = false; }).catch(() => { scannerStarted = false; });
            }
            scannerModal.classList.remove('active');
        }

        manualSubmitBtn.addEventListener('click', function() {
            const num = driverNumberInput.value.trim();
            if (num) { loadDriver(num);
                showPage('driver'); } else alert("Entrez un numéro");
        });

        driverNumberInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                const num = driverNumberInput.value.trim();
                if (num) { loadDriver(num);
                    showPage('driver'); }
            }
        });

        // ============================================================
        // RATING SYSTEM
        // ============================================================
        let selectedRating = 0;
        let ratedDriverId = null;

        starContainer.querySelectorAll('.star').forEach(star => {
            star.addEventListener('click', function() {
                selectedRating = parseInt(this.dataset.value);
                updateStars();
            });
            star.addEventListener('mouseenter', function() {
                const val = parseInt(this.dataset.value);
                starContainer.querySelectorAll('.star').forEach(s => {
                    s.classList.toggle('active', parseInt(s.dataset.value) <= val);
                });
            });
            star.addEventListener('mouseleave', function() {
                updateStars();
            });
        });

        function updateStars() {
            starContainer.querySelectorAll('.star').forEach(s => {
                s.classList.toggle('active', parseInt(s.dataset.value) <= selectedRating);
            });
            const texts = ['', '⭐ Très mauvais', '⭐ Mauvais', '⭐ Moyen', '⭐ Bon', '⭐ Excellent'];
            ratingText.textContent = selectedRating > 0 ? texts[selectedRating] : 'Sélectionnez une note';
        }

        loadDriverForRatingBtn.addEventListener('click', function() {
            const num = ratingDriverInput.value.trim();
            if (!num) { showNotif('⚠️ Veuillez entrer un numéro de conducteur', true); return; }

            database.ref('drivers/driver_' + num).once('value').then(function(snapshot) {
                const data = snapshot.val();
                if (!data) {
                    showNotif('⚠️ Conducteur introuvable', true);
                    ratingDriverInfo.style.display = 'none';
                    return;
                }
                ratedDriverId = 'driver_' + num;
                ratingDriverName.textContent = data.name || 'Conducteur ' + num;
                ratingDriverId.textContent = 'N°: ' + num;
                ratingDriverInfo.style.display = 'block';
                selectedRating = 0;
                updateStars();
                showNotif('✅ Conducteur trouvé, notez-le !');
            });
        });

        submitRatingBtn.addEventListener('click', function() {
            if (!ratedDriverId) { showNotif('⚠️ Veuillez d\'abord charger un conducteur', true); return; }
            if (selectedRating === 0) { showNotif('⚠️ Veuillez sélectionner une note', true); return; }

            database.ref('driver-ratings/' + ratedDriverId).push({
                rating: selectedRating,
                customerId: currentUserId || currentCustomerId,
                createdAt: new Date().toISOString()
            }).then(() => {
                database.ref('driver-ratings/' + ratedDriverId).once('value').then(function(ratingsSnap) {
                    const ratings = ratingsSnap.val();
                    let total = 0,
                        count = 0;
                    if (ratings) {
                        Object.values(ratings).forEach(r => {
                            total += r.rating;
                            count++;
                        });
                    }
                    const avg = count > 0 ? (total / count) : selectedRating;
                    database.ref('drivers/' + ratedDriverId).update({ rating: avg.toFixed(1) });
                    showNotif('✅ Évaluation envoyée ! Merci ⭐');
                    selectedRating = 0;
                    updateStars();
                    ratedDriverId = null;
                    ratingDriverInfo.style.display = 'none';
                    ratingDriverInput.value = '';
                });
            }).catch(() => {
                showNotif('❌ Erreur, veuillez réessayer', true);
            });
        });

        // ============================================================
        // CONTACT
        // ============================================================
        emailBtn.onclick = () => window.location.href = 'mailto:support@banamoto.com';
        whatsappBtn.onclick = () => window.open('https://wa.me/16124132091', '_blank');

        // ============================================================
        // ===== CHAT SYSTEM =====
        // ============================================================
        function setupChatRoom(requestId, driverId) {
            // Create a unique chat room ID based on the request
            chatRoomId = 'chat_' + requestId;

            // Show chat button
            openChatBtn.style.display = 'flex';
            openChatBtn.innerHTML = '<i class="fas fa-comment-dots"></i> 💬 Chat avec le conducteur<span class="chat-notif-badge" id="chatNotifBadge">0</span>';

            // Reset unread count
            unreadCount = 0;
            chatNotifBadge.textContent = '0';
            chatNotifBadge.style.display = 'none';

            // Listen for messages
            if (chatListener) chatListener.off();
            chatListener = database.ref('chat/' + chatRoomId);
            chatListener.on('value', function(snapshot) {
                const messages = snapshot.val();
                renderChatMessages(messages);
            });

            console.log("💬 Chat room set up:", chatRoomId);
        }

        function closeChatRoom() {
            if (chatListener) {
                chatListener.off();
                chatListener = null;
            }
            chatRoomId = null;
            chatModal.classList.remove('active');
            openChatBtn.style.display = 'none';
            console.log("💬 Chat room closed");
        }

        function renderChatMessages(messages) {
            const wasOpen = chatModal.classList.contains('active');
            const previousHeight = chatMessages.scrollHeight;
            const previousScroll = chatMessages.scrollTop;
            
            chatMessages.innerHTML = '';
            if (!messages) {
                chatMessages.innerHTML = '<div class="chat-empty">📭 Pas encore de messages</div>';
                return;
            }

            const messageList = Object.values(messages);
            if (messageList.length === 0) {
                chatMessages.innerHTML = '<div class="chat-empty">📭 Pas encore de messages</div>';
                return;
            }

            // Sort by timestamp
            messageList.sort((a, b) => (a.timestamp || 0) - (b.timestamp || 0));

            let newMessages = false;
            messageList.forEach(msg => {
                const div = document.createElement('div');
                const isSent = msg.sender === currentUserId;
                div.className = `chat-message ${isSent ? 'sent' : 'received'}`;
                const time = msg.timestamp ? new Date(msg.timestamp).toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' }) : '';
                div.innerHTML = `${msg.text}<span class="msg-time">${time}</span>`;
                chatMessages.appendChild(div);
                
                // Check if it's a new message from the driver (not from us)
                if (!isSent && msg.sender !== currentUserId && !wasOpen) {
                    newMessages = true;
                }
            });

            // Update unread count if chat is closed
            if (!wasOpen && newMessages) {
                unreadCount++;
                chatNotifBadge.textContent = unreadCount;
                chatNotifBadge.style.display = 'flex';
                // Show a notification
                showNotif('💬 Nouveau message du conducteur!');
            }

            // Scroll to bottom if chat is open
            if (wasOpen) {
                chatMessages.scrollTop = chatMessages.scrollHeight;
            }
        }

        function sendChatMessage() {
            const text = chatInput.value.trim();
            if (!text || !chatRoomId) return;

            const messageData = {
                text: text,
                sender: currentUserId || currentCustomerId,
                senderName: 'Client',
                timestamp: Date.now()
            };

            database.ref('chat/' + chatRoomId).push(messageData).then(() => {
                chatInput.value = '';
                chatInput.focus();
                // Reset unread count when user sends a message
                unreadCount = 0;
                chatNotifBadge.textContent = '0';
                chatNotifBadge.style.display = 'none';
            }).catch(err => {
                console.error("Chat send error:", err);
                showNotif('❌ Erreur d\'envoi du message', true);
            });
        }

        // ===== CHAT EVENT LISTENERS =====
        openChatBtn.addEventListener('click', function() {
            if (!chatRoomId) {
                showNotif('⚠️ Aucun trajet actif pour discuter', true);
                return;
            }
            chatModal.classList.add('active');
            // Reset unread count when opening chat
            unreadCount = 0;
            chatNotifBadge.textContent = '0';
            chatNotifBadge.style.display = 'none';
            chatInput.focus();
            setTimeout(() => {
                chatMessages.scrollTop = chatMessages.scrollHeight;
            }, 100);
        });

        closeChatBtn.addEventListener('click', function() {
            chatModal.classList.remove('active');
        });

        // Close chat when clicking outside the box
        chatModal.addEventListener('click', function(e) {
            if (e.target === chatModal) {
                chatModal.classList.remove('active');
            }
        });

        sendChatBtn.addEventListener('click', sendChatMessage);

        chatInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                sendChatMessage();
            }
        });

        // Initially hide chat button
        openChatBtn.style.display = 'none';

        // ============================================================
        // INIT
        // ============================================================
        document.addEventListener('DOMContentLoaded', function() {
            initAuth().then(() => {
                initMap();
                driverDistance.textContent = "?";
                driverEta.textContent = "...";
                console.log("✅ BanaMoto Passenger App - BROADCAST MODEL + CHAT!");
                console.log("🆔 User ID:", currentUserId);
                console.log("📡 Drivers will accept the ride (no auto-assign)");
                console.log("💬 Chat available when ride is accepted!");
                
                database.ref('ride-requests').on('child_changed', function(snapshot) {
                    const request = snapshot.val();
                    if (request && request.status === 'accepted' && request.driverId) {
                        console.log("🔔 Ride accepted by driver:", request.driverId);
                        currentDriverId = request.driverId;
                        if (etaInterval) clearInterval(etaInterval);
                        updateETA();
                        etaInterval = setInterval(updateETA, 3000);
                    }
                });
            });
        });
    </script>
</body>
</html>
