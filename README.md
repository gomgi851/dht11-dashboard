# DHT11 온습도 모니터

ESP32에 연결한 DHT11 센서의 온도와 습도를 브라우저에서 실시간으로 보는 옛날 BIOS 화면풍 대시보드입니다. HTML 파일 하나로 동작합니다.

## 사용법

1. Chrome 또는 Edge로 `dht11_dashboard.html`을 엽니다. (Web Serial이 필요합니다)
2. ESP32를 USB로 연결하고 `C` 키 또는 **ESP32 연결**을 누릅니다. (115200 baud)

시리얼로 아래 형식 중 하나를 한 줄씩 보내면 됩니다.

- `Humidity: 45 %  |  Temp: 23.0 C`
- `23.0,45` (온도, 습도)
- `{"t":23.0,"h":45}`

CPU·GPU 온도와 메모리 사용률은 LibreHardwareMonitor의 웹 서버(`localhost:8085`)가 켜져 있을 때 표시됩니다.
측정 기록은 브라우저에만 저장되며 CSV로 내보낼 수 있습니다.
