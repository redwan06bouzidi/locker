<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>جاري التحقق...</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      background: #0a0a0f;
      font-family: Arial, sans-serif;
    }
    .loader {
      text-align: center;
      color: #f0f0f5;
    }
    .spinner {
      width: 50px;
      height: 50px;
      border: 4px solid rgba(255,107,0,0.2);
      border-top: 4px solid #ff6b00;
      border-radius: 50%;
      animation: spin 0.8s linear infinite;
      margin: 0 auto 20px auto;
    }
    @keyframes spin {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }
  </style>
</head>
<body>
  <div class="loader">
    <div class="spinner"></div>
    <p>جاري تجهيز البث، يرجى الانتظار...</p>
  </div>

  <script>
    var params = new URLSearchParams(window.location.search);
    var destination = params.get('url');
    
    if (destination && destination !== 'null') {
      sessionStorage.setItem('savedDestination', destination);
    }
    
    // رابط Smart Link من OGAds (من صورتك)
    var OGADS_SMART_LINK = 'https://appchecker.space/sl/jxdqy';
    
    window.location.href = OGADS_SMART_LINK;
  </script>
</body>
</html>
