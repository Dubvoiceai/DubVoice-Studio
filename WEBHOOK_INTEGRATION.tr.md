# DubVoice Studio — MCP ve REST API Entegrasyon Rehberi

> 🇬🇧 [English](WEBHOOK_INTEGRATION.en.md)

DubVoice Studio bilgisayarınızda küçük bir sunucu çalıştırır. Diğer programlar bu sunucu üzerinden uygulamayı sizin penceresinde kullandığınız gibi kullanabilir:

- **Yapay zekâ ajanları** (Claude Code, Codex, Cursor, Claude Desktop) **MCP** ile bağlanır.
- **Otomasyonlar ve betikler** (n8n, Make, Zapier, Python, Node.js, PowerShell) **REST** ile bağlanır.

Her üretim, **Ayarlar**'daki dubvoice.ai hesabıyla çalışır ve o hesabın kredisini harcar. Sonuçlar, uygulamada üretmişsiniz gibi çıktı klasörlerinize kaydedilir.

Uç noktaların, alanların ve model tablolarının tamamı [İngilizce rehberde](WEBHOOK_INTEGRATION.en.md) bulunur. Bu sayfa kurulumu, temel akışı ve hata kodlarını Türkçe anlatır.

---

## 1. Hızlı başlangıç

1. **DubVoice Studio → MCP & REST API** sayfasını açın.
2. **Oluştur**'a basarak `dv_` ile başlayan yerel bir API anahtarı üretin, sonra **Kopyala**'ya basın.
3. **Sunucuyu Başlat**'a basın. Varsayılan adres `http://127.0.0.1:8770`'dir. Uygulama her açıldığında sunucunun başlaması için **otomatik başlat** kutusunu işaretleyin.
4. Sunucunun yanıt verdiğini kontrol edin:

```bash
curl http://127.0.0.1:8770/api/health
```

`"dubvoice_key": false` görürseniz **Ayarlar**'da dubvoice.ai anahtarı yoktur. Anahtar ekleyene kadar üretim istekleri `NO_DUBVOICE_KEY` hatası verir.

> Yerel anahtar (`dv_…`) yalnızca bu yerel sunucuyu korur. dubvoice.ai anahtarınız (`sk_live_…`) **değildir**; o anahtar uygulamanın içinde kalır.

## 2. Kimlik doğrulama

`/`, `/api/health` ve `/api/files/{ad}` dışındaki her uç nokta yerel anahtarı ister. Anahtarı şu başlıklardan biriyle gönderin:

```
X-API-Key: dv_yerel_anahtariniz
Authorization: Bearer dv_yerel_anahtariniz
```

Anahtar eksik ya da yanlışsa sunucu `401` döner.

## 3. Bir istek nasıl çalışır

Üretim eşzamansızdır (asenkron):

```
POST /api/{tür}/generate   →  202 {"task_id": "3f9c1a2b", "status": "pending", "poll_url": "/api/status/3f9c1a2b"}
GET  /api/status/3f9c1a2b  →  {"status": "running", "progress": 40, ...}
GET  /api/status/3f9c1a2b  →  {"status": "completed", "results": ["http://127.0.0.1:8770/api/files/....png"], ...}
GET  /api/files/....png    →  dosya
```

- İstek gövdesi, görev başlamadan **önce** kontrol edilir. Hatalı istek adlandırılmış bir hatayla `400` döner ve kredi harcanmaz.
- Görsel ve ses için 3–5 saniyede, video ve müzik için 10–15 saniyede bir durum sorgulayın.
- `{tür}` şunlardan biridir: `image`, `video`, `tts`, `dialogue`, `sound-effect`, `music`, `translate`, `stock-video`, `speech-to-text`, `voice-changer`, `dubbing`.

## 4. Uç noktalar

| Yöntem | Yol | Açıklama |
|---|---|---|
| GET | `/api/health` | Sunucu durumu (anahtar gerekmez) |
| GET | `/api/models` | Tüm modeller ve sınırları. `?type=image\|video\|tts\|music\|audio\|text` ile süzülebilir |
| GET | `/api/account` | dubvoice.ai kredi bakiyesi |
| GET | `/api/characters` | Karakter kütüphanesi (`@ad` referansları) |
| POST | `/api/{tür}/generate` | Görev başlatır |
| GET | `/api/status/{task_id}` | Görev durumu, ilerleme ve sonuçlar |
| GET | `/api/tasks` | Son 50 görev |
| POST | `/api/stop/{task_id}` · `/api/stop` | Bir görevi ya da bekleyen ve çalışan tüm görevleri durdurur |
| GET | `/api/files/{ad}` | Sonuç dosyasını indirir |
| POST | `/mcp` | MCP uç noktası |
| GET | `/mcp/setup?key=…` | Ajanlar için kurulum talimatı |

## 5. Örnek gövdeler

**Görsel**

```json
{"prompt": "@anna kırmızı paltolu, karlı sokak, sinematik", "model": "nano-banana-2",
 "aspect_ratio": "16:9", "resolution": "2K", "count": 2,
 "reference_images": [{"path": "C:\\refs\\anna.png", "name": "anna"}]}
```

**Video**: `model` zorunludur. Oran, çözünürlük ve süre modelin sınırlarına uymalıdır.

```json
{"prompt": "kedi masaya zıplıyor, ağır çekim", "model": "veo-3.1-fast",
 "aspect_ratio": "16:9", "resolution": "1080p", "mode": "frame",
 "reference_images": ["C:\\kareler\\baslangic.png", "C:\\kareler\\bitis.png"]}
```

**Seslendirme**: sağlayıcı `elevenlabs`, `minimax`, `edge`, `vbee` ya da `fishaudio` olabilir. Kokoro kaldırıldı ve `410` döner.

```json
{"provider": "edge", "voice_id": "tr-TR-EmelNeural", "text": "Merhaba, DubVoice Studio'dan selamlar."}
```

**Müzik**: Suno 5.000 kredi, Flow Music 3.000 kredi.

```json
{"provider": "suno", "prompt": "yaz geceleri hakkında enerjik bir synth-pop şarkı"}
```

**Çeviri**

```json
{"text": "Good morning!", "target_language": "Turkish"}
```

Dosya alan yerlere (referans görseller, başlangıç kareleri, ses) bilgisayardaki tam dosya yolunu, herkese açık bir URL'yi, bir data URI'yi ya da `{"path": "...", "name": "..."}` nesnesini gönderebilirsiniz. Büyük dosyaları uygulama dubvoice.ai depolamasına kendisi yükler.

## 6. Hata kodları

### Görev başlamadan (HTTP 4xx, kredi harcanmaz)

| Kod | Anlamı |
|---|---|
| `MISSING_PROMPT` · `MISSING_TEXT` · `MISSING_MODEL` · `MISSING_VOICE` · `MISSING_FIELD` | Zorunlu bir alan eksik |
| `UNKNOWN_MODEL` · `INVALID_PROVIDER` | Bilinmeyen model ya da sağlayıcı |
| `INVALID_ASPECT_RATIO` · `INVALID_RESOLUTION` · `INVALID_DURATION` · `INVALID_MODE` · `INVALID_COUNT` · `INVALID_LANGUAGE` | Değer modelin kabul ettiklerinin dışında; mesaj izin verilen değerleri listeler |
| `MISSING_REFERENCE` · `REFERENCE_NOT_FOUND` · `TOO_MANY_REFERENCES` | Dosya eksik ya da bulunamadı, veya model sınırından fazla referans var |
| `FORBIDDEN_ORIGIN` (403) | İstek başka bir sitedeki web sayfasından geldi |
| `PROVIDER_RETIRED` (410) | Sağlayıcı kaldırıldı (Kokoro) |
| `PAYLOAD_TOO_LARGE` (413) | Gövde 50 MB'tan büyük; base64 yerine dosya yolu gönderin |
| `NO_DUBVOICE_KEY` (503) | Ayarlar'da dubvoice.ai anahtarı yok |

### Görev çalışırken (`status: "failed"`)

| `error` başlangıcı | Anlamı |
|---|---|
| `CONTENT_POLICY` | İstem ya da görsel, sağlayıcının güvenlik filtresine takıldı |
| `INVALID_API_KEY` | Ayarlar'daki dubvoice.ai anahtarı geçersiz |
| `INSUFFICIENT_CREDITS` | Kredi yetersiz |
| `RATE_LIMITED` · `QUOTA_EXCEEDED` | Çok fazla istek gönderildi ya da günlük kota doldu; daha sonra tekrar deneyin |
| `STOPPED_BY_CLIENT` | `/api/stop` ile durduruldu |
| `MAINTENANCE` | dubvoice.ai bakımda |
| `TIMEOUT` | Sağlayıcı zamanında bitiremedi |

## 7. Yapay zekâ ajanları için MCP

En kolay yol: **MCP & REST API** sayfasında **Bağlan → Tek prompt (her ajan)** seçeneğini seçin, **Kopyala**'ya basın ve metni ajanınıza yapıştırın. Ajan `/mcp/setup` sayfasını okuyup kendini kurar.

Elle kurulum, örneğin **Claude Code** için:

```bash
claude mcp add --transport http --scope user dubvoice-studio http://127.0.0.1:8770/mcp --header "Authorization: Bearer dv_yerel_anahtariniz"
```

Codex, Cursor ve Claude Desktop ayarları [İngilizce rehberde](WEBHOOK_INTEGRATION.en.md#8-mcp-for-ai-agents) yer alır.

**Araçlar:** `list_models`, `get_account`, `list_characters`, `generate_image`, `generate_video`, `text_to_speech`, `generate_music`, `sound_effect`, `translate`, `get_task`, `list_tasks`, `stop_task`. `generate_*`, `text_to_speech`, `sound_effect` ve `translate` kredi harcar.

## 8. PowerShell örneği

```powershell
$h = @{ "X-API-Key" = "dv_yerel_anahtariniz" }
$body = @{ prompt = "şafakta bir deniz feneri"; model = "nano-banana-2"; aspect_ratio = "9:16" } | ConvertTo-Json
$t = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8770/api/image/generate -Headers $h -Body $body -ContentType "application/json; charset=utf-8"
do { Start-Sleep 4; $s = Invoke-RestMethod -Uri "http://127.0.0.1:8770/api/status/$($t.task_id)" -Headers $h } while ($s.status -in "pending","running")
$s.results
```

Python, JavaScript, cURL ve n8n örnekleri [İngilizce rehberdedir](WEBHOOK_INTEGRATION.en.md#9-examples).

## 9. Güvenlik

- Sunucu yalnızca **127.0.0.1** üzerinde dinler; ağdaki başka bilgisayarlar erişemez.
- Kredi harcayan her istek yerel anahtar ister. **Oluştur** ile anahtarı istediğiniz zaman değiştirebilirsiniz.
- Başka sitelerdeki web sayfalarından gelen istekler `403` ile reddedilir.
- dubvoice.ai anahtarınız (`sk_live_…`) bu sunucu üzerinden uygulamanın dışına çıkmaz.

## 10. Sorun giderme

| Sorun | Çözüm |
|---|---|
| `Connection refused` | **MCP & REST API** sayfasından sunucuyu başlatın |
| 8770 portu dolu | Sayfadan portu değiştirin, sonra ajanınızı ya da otomasyonunuzu güncelleyin |
| `401` | Anahtarı sayfadan tekrar kopyalayın. Yeni oluşturulan anahtar eskisinin yerini alır |
| `503 NO_DUBVOICE_KEY` | **Ayarlar**'a dubvoice.ai anahtarınızı ekleyin |
| `INSUFFICIENT_CREDITS` | [dubvoice.ai](https://www.dubvoice.ai) üzerinden kredi yükleyin |
| Görev uzun süre `running` kalıyor | Video ve müzik birkaç dakika sürebilir. Uygulamadaki **Detaylı Günlük** her adımı gösterir |

---

[DubVoice Studio](README.md) · [dubvoice.ai](https://www.dubvoice.ai) · [DubVoice API belgeleri](https://www.dubvoice.ai/docs)
