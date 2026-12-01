# CE DENT CMU — Event Face-Search Web Portal (Vercel Frontend)

หน้าเว็บค้นหาภาพงานประชุมด้วยใบหน้าสำหรับ **CE DENT CMU** โฮสต์บน **Vercel** (`https://face-fineimage.vercel.app`) เชื่อมต่อกับ **Windows InsightFace GPU AI Engine** ผ่าน Cloudflare Tunnel

## เปลี่ยนลิงก์ Cloudflare Tunnel ในอนาคต
แก้เพียงไฟล์เดียวคือ `config.json` (แก้บนเว็บ GitHub ได้เลย Vercel จะ Deploy ใหม่อัตโนมัติภายในไม่กี่วินาที):
```json
{
  "api_base_url": "https://<ลิงก์ใหม่>.trycloudflare.com",
  "default_event_id": "ce_neo_hexa_2026_dec2"
}
```
สามารถส่งลิงก์แบบระบุอีเวนต์ได้ทันที เช่น:
- `https://face-fineimage.vercel.app/`
- `https://face-fineimage.vercel.app/portal/ce_neo_hexa_2026_dec2`
- `https://face-fineimage.vercel.app/?event_id=ce_neo_hexa_2026_dec2`
