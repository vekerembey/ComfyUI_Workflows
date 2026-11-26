# ComfyUI Workflows

![ComfyUI Workflows](https://github.com/vekerembey/ComfyUI_Workflows/blob/main/kapak.png?raw=true)

ComfyUI eğitimlerimde kullandığım 11 iş akışını burada paylaşıyorum. Metinden görsel üretebilir, bir görseli referans alarak düzenleme yapabilir, sesli video oluşturabilir, arka plan kaldırabilir veya bir ses örneğiyle metin seslendirebilirsiniz. Her iş akışı bağımsız bir JSON dosyasıdır.

[Tüm iş akışları](./ComfyUI_Workflows/) · [YouTube eğitimleri](https://www.youtube.com/@vekerembey) · [Instagram](https://www.instagram.com/vekerembey/)

## İş akışı kataloğu

### Görsel üretimi ve düzenleme

| İş akışı | Ne için kullanılır? | Örnek |
|---|---|---|
| [Anima Turbo](./ComfyUI_Workflows/Anima_Turbo_ComfyUI_Workflow.json) | Metinden görsel üretir. CyberRealistic Anima Turbo ile başlar ve isteğe bağlı LoRA girişi sunar. | [PNG](./ComfyUI_Workflows/Anima_Turbo_ComfyUI_Workflow.png) |
| [FLUX.3 Image Klein](./ComfyUI_Workflows/Flux3_Image_Klein_ComfyUI_Workflow.json) | Metinden görsel üretir. Bir görselin içeriğini üretime taşımak için `ReferenceMultiLatent` üzerinden referans bağlanabilir. | [PNG](./ComfyUI_Workflows/Flux3_Image_Klein_ComfyUI_Workflow.png) |
| [Krea 2 Turbo](./ComfyUI_Workflows/Krea2_ComfyUI_Workflow.json) | `TextEncodeKrea2` ile prompt’u işler ve Krea 2 Turbo ile görsel üretir. Kayıtlı çözünürlük ayarı 2 MP’dir. | [PNG](./ComfyUI_Workflows/Krea2_ComfyUI_Workflow.png) |
| [MiniMax H3 Image](./ComfyUI_Workflows/Minimax_H3_Image_ComfyUI_Workflow.json) | İki `KSampler Advanced` ve iki ayrı conditioning düğümüyle görsel üretir. İkinci aşamanın prompt’u ayrıca düzenlenebilir. Görsel düzenleme için `image_0` girişi kullanılır. | [PNG](./ComfyUI_Workflows/Minimax_H3_Image_ComfyUI_Workflow.png) |
| [MOSS Image](./ComfyUI_Workflows/Moss_Image_ComfyUI_Workflow.json) | Metinden görsel üretir. Kompozisyonu bir referansın derinliğiyle yönlendirmek için isteğe bağlı MoGe ve MOSS depth kontrol kolu bulunur. | [PNG](./ComfyUI_Workflows/Moss_Image_ComfyUI_Workflow.png) |
| [Qwen Image 2.1](./ComfyUI_Workflows/Qwen_Image_21_ComfyUI_Workflow.json) | Metinden üretim ve referansla düzenleme yapar. `TextEncodeQwenImage21` düğümünde birden fazla görsel girişi bulunur. | [PNG](./ComfyUI_Workflows/Qwen_Image_21_ComfyUI_Workflow.png) |

### Video, maskeleme ve medya analizi

| İş akışı | Girdi ve çıktı | Örnek |
|---|---|---|
| [MiniMax H3 Video](./ComfyUI_Workflows/Minimax_H3_Video_ComfyUI_Workflow.json) | Prompt ile sesli video üretir. Görsel ve video referansı için hazır bağlantı alanları, çözünürlük artırmak için isteğe bağlı latent upscale kolu vardır. Kayıtlı çıktı 24 FPS, H.264 MP4’tür. | [MP4](./ComfyUI_Workflows/Minimax_H3_Video_ComfyUI_Workflow.mp4) |
| [RemoveBG / MultiMatte](./ComfyUI_Workflows/RemoveBG_Masking_ComfyUI_Workflow.json) | Görseldeki hedefi metinle tarif ederek arka planı ayırır. Saydam arka planlı görseli ve gri tonlu maskeyi ayrı dosyalara kaydeder. | [PNG](./ComfyUI_Workflows/RemoveBG_Masking_ComfyUI_Workflow.png) |
| [LLM · Metin, Görsel, Video ve Ses](./ComfyUI_Workflows/LLM_ImageVideoSound_ComfyUI_Workflow.json) | Sistem talimatı ve kullanıcı prompt’undan metin yanıtı üretir. `TextGenerateV2` üzerinde görsel, video ve ses girişleri bulunur. Kullanılabilir medya türleri seçtiğiniz modele bağlıdır. | — |

### Ses üretimi

| İş akışı | Ne zaman seçilmeli? | Çıktı |
|---|---|---|
| [Fish Audio Drama 3 · Ses klonlama](./ComfyUI_Workflows/VoiceCloning_Fish_Audio_Drama3_ComfyUI_Workflow.json) | Elinizde örnek bir konuşma kaydı varsa kullanın. Qwen3-ASR kaydı yazıya döker, Drama 3 sesi kodlar ve yeni metni bu sesle okur. Ses profili daha sonra kullanılmak üzere kaydedilebilir. | FLAC ve yeniden kullanılabilir ses profili |
| [Fish Audio Drama 3 · Seslendirme ve diyalog](./ComfyUI_Workflows/VoiceDialogue_Fish_Audio_Drama3_ComfyUI_Workflow.json) | Metni kayıtlı bir sesle veya modelin oluşturduğu yeni bir sesle okutmak için kullanın. JSON’da `Load Voice` bağlı gelir. Referanssız üretim için bu bağlantıyı kaldırın. | FLAC |

## Hızlı başlangıç

1. Tablodan kullanmak istediğiniz **JSON** bağlantısını açın ve GitHub’da **Download raw file** düğmesiyle dosyayı indirin. İş akışı verisi içeren orijinal PNG ve video dosyaları da ComfyUI’ye yüklenebilir.
2. JSON’u ComfyUI çalışma alanına sürükleyin. Eksik düğüm uyarısı alırsanız **Manager → Install Missing Custom Nodes** üzerinden ilgili paketleri kurup ComfyUI’yi yeniden başlatın.
3. Grafik üzerindeki model yükleyicilerini kontrol edin. Dosya adları yerel kurulumunuzda farklıysa `UNETLoader`, `CLIPLoader` ve `VAELoader` listelerinden uyumlu dosyaları seçin.
4. Prompt’u yazın ve kullanacağınız referans dosyalarını yükleyin. `kaffi.jpg` veya `robot_unitree.mp4` gibi kayıtlı örnek adları görürseniz kendi medyanızı seçin. Kullanmak istediğiniz referansın ilgili düğüme bağlı olduğunu kontrol edip **Run** ile üretimi başlatın.

## Model ve düğüm gereksinimleri

Yalnızca kullanacağınız iş akışının modellerini indirmeniz yeterlidir. Aşağıdaki adlar JSON’larda kayıtlı seçimlerdir.

| İş akışı | Ana model | Metin kodlayıcısı ve VAE / codec |
|---|---|---|
| Anima Turbo | `CyberRealistic_AnimaTurbo_V7.0_int8_convrot.safetensors` | `qwen_3_06b_base.safetensors` · `qwen_image_vae.safetensors` |
| FLUX.3 Image Klein | `flux3-image-klein-int8-convrot.safetensors` | `qwen3vl_4b_uncensored_int8_convrot.safetensors` · `flux2-vae.safetensors` |
| Krea 2 Turbo | `krea2_turbo_fp8_scaled.safetensors` | `qwen3vl_4b_uncensored_int8_convrot.safetensors` · `Wan2_1_VAE_fp32.safetensors` |
| MiniMax H3 Image | `minimax_h3_image_pruned_int8_convrot.safetensors` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` · `minimax_h3_t1_image_vae_step1597.safetensors` |
| MiniMax H3 Video | `fasth3_omniref_8step_pruned_int8_convrot.safetensors` | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` · Video için `minimax_h3_video_vae_fp16.safetensors`, ses için `minimax_h3_audio_vae_fp32.safetensors` |
| MOSS Image | `MossImageBaseINT8.safetensors` | `qwen3.5_9b_w4a8_gptq.safetensors` · `flux2-vae.safetensors` |
| Qwen Image 2.1 | `qwen_image_2.1_int8_convrot.safetensors` | `qwen3-vl-8b-heretic-1.3.0-int8convrot.safetensors` · `qwen_image_2.1_vae_bf16.safetensors` |
| LLM | `qwen3-vl-8b-heretic-1.3.0-int8convrot.safetensors` | `CLIPLoader` ile yüklenir. |
| RemoveBG | `MultiMatte-fp8` | İlk çalıştırmada indirilebilir. [Düğüm paketi](https://github.com/1038lab/ComfyUI-RMBG) · [Model dosyaları](https://huggingface.co/1038lab/MultiMatte) |
| Drama 3 | `drama3_int8experts_bf16.safetensors` | `drama3_codec.safetensors` · Ses klonlamada otomatik yazıya dökme için `qwen3_asr_1.7b_bf16.safetensors`. [Drama 3](https://huggingface.co/PedroMarinhoDev/Drama-3-ComfyUI) · [Qwen3-ASR](https://huggingface.co/PedroMarinhoDev/Qwen3-ASR-ComfyUI) |

Standart ComfyUI kurulumunda ana üretim modelleri `models/diffusion_models/`, metin kodlayıcıları `models/text_encoders/`, VAE ve codec dosyaları `models/vae/`, LoRA dosyaları `models/loras/` altında tutulur. Drama 3 klonlama akışındaki Qwen3-ASR modeli için `models/asr/` kullanılır.

## Akışlara özel kullanım notları

- **MOSS ile derinlik kontrolü:** `moss_image_color_depth_control` LoRA’sını seçin. Mavi depth grubundaki düğümleri seçip `Ctrl+B` ile etkinleştirin. Grubun `positive` ve `negative` çıkışlarını sampler’a bağlayın. Referanstan derinlik çıkarmak için MoGe düğümleri gerekir.
- **MiniMax H3 Video ile upscale:** Normal üretimde `Create Video (Normal)` çıkışı kullanılır. Upscale için ilgili grubu `Ctrl+B` ile etkinleştirin, `minimax_h3_latent_upscaler_3d_bf16.safetensors` modelini seçin ve `Create Video (Upscaled)` çıkışını `Save Video` girişine bağlayın.
- **LLM ile medya analizi:** Kayıtlı grafikte `TextGenerateV2` düğümüne model, sistem talimatı ve kullanıcı prompt’u bağlıdır. Bir görseli, videoyu veya sesi analiz etmek için medyayı ayrıca karşılık gelen girişe bağlayın. Sonuç metin olarak gösterilir.
- **Drama 3 ile Türkçe ses klonlama:** Kaynak kaydın dili Türkçeyse `Qwen3-ASR Transcribe` düğümündeki kayıtlı `English` seçimini değiştirin. Metni kendiniz girmek isterseniz ASR’nin metin bağlantısını kaldırıp konuşmanın dökümünü `Drama 3 Encode Voice` düğümüne yazın.

## Eğitimler ve iletişim

ComfyUI eğitimleri ve iş akışlarının uygulamalı örnekleri için takip edebilirsiniz. [YouTube · @vekerembey](https://www.youtube.com/@vekerembey) · [Instagram · @vekerembey](https://www.instagram.com/vekerembey/)

Yapay zekâyı etik, ahlaki ve yasal sınırlar çerçevesinde kullanınız.
