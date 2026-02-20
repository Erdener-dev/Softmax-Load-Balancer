# Agentic Load Balancing Simulation

Bu proje, zamanla değişen (non-stationary) ve gürültülü (noisy) performans gösteren sunucular (server) arasında gecikmeyi (latency) minimize etmek amacıyla geliştirilmiş bir istemci-taraflı yük dengeleyici (client-side load balancer) simülasyonudur.

## 🚀 Proje Hakkında
Klasik Round-Robin veya Random seçim algoritmaları yerine, geçmiş performans verilerine (ödül) dayalı olarak olasılıksal seçim yapan **Softmax Action Selection** algoritması kullanılmıştır. Proje, "Agentic Kodlama" prensipleriyle (büyük dil modelleri yönlendirilerek) Java dilinde sıfırdan inşa edilmiştir.

## 🧠 Çözülen Temel Problemler
1. **Nümerik Stabilite (Overflow):** Softmax formülündeki $e^Q$ hesaplamaları sırasında oluşabilecek hafıza taşması problemi, en büyük Q değerinin diğerlerinden çıkarılması ($Q - Q_{max}$) matematiksel hilesiyle çözülmüştür.
2. **Non-stationary Ortama Adaptasyon:** Sunucu performanslarının zamanla değişmesine ayak uydurabilmek için "Constant Step-Size" ($\alpha$) yöntemi kullanılmış, böylece sistemin eski verileri unutarak güncel duruma adapte olması sağlanmıştır.

## 🛠️ Teknolojiler ve Analiz
* **Dil:** Java (JDK 17/21)
* **Algoritma:** Çok Kollu Canavar (Multi-Armed Bandit) - Softmax
* **Time Complexity:** $O(K)$ (Her bir istek için, K = Sunucu Sayısı)

## 📂 Dosya Yapısı
* `Server.java`: Zamanla değişen ve gürültülü gecikme süresi üreten simüle edilmiş sunucu sınıfı.
* `SoftmaxLoadBalancer.java`: Nümerik stabiliteye sahip karar algoritmasını barındıran yük dengeleyici sınıfı.
* `Simulation.java`: Sistemi başlatan, 10.000 istek atan ve konsol çıktılarını üreten ana test sınıfı.
