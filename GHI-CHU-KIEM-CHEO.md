# Ghi chú kiểm chéo — The One-Sentence Dev Horror Story ($2, 0 phí)

Kèo: https://make.fun/bounty/u-pad1221-the-one-sentence-dev-horror-story-767a61c9
Đóng 11/12 07:10 VN; blind 1 hôm nay 15:12, blind 2 23:11, chung kết 11/12 07:10.
Gate: đúng 1 câu, tối đa 200 ký tự, entry.txt UTF-8.

## Câu dự thi (bản chuẩn Codex, dùng nguyên văn)

> When a production-only bug printed a death certificate for the patient in bed 12 six minutes before he died, Priya opened the print queue and found her name under Printing.

172 ký tự, 1 dòng, đúng 1 dấu chấm cuối câu, ASCII thuần.
Codex task: https://chatgpt.com/local/6b19f459-00e8-83ec-a90c-a955a4b99023
Tự chấm Codex: 10/10 cả 5 tiêu chí (bug chỉ ở production, giường 12 + 6 phút
leo thang 3 nhịp, tên Priya dưới trạng thái Printing tạo cú kết lạnh gáy).
Bản chuẩn lưu: `~/workspace/make-fun-keo/codex-ban-chuan/2026-12-10/dev-horror-story-codex.txt`
(2 dự phòng: Eli rm -rf 184 ký tự; Sam camera 190 ký tự).

## Tự kiểm (Nâu làm trực tiếp, phiên dựng repo con dừng vì cờ trên repo mẫu)

- `main.py` chạy 2 lần với `MAKEFUN_OUTPUT_DIR=/tmp/horror-fix`: exit 0 cả 2 lần,
  đầu ra giống hệt từng byte, sha256 `987a96429a513081f1bc1831bb74794bac9b636b3b660c87dfeab957f96ca46d`
  khớp `entry.txt`, 172 ký tự, mode 0644.
- Đường lỗi (bản sao không có `entry.txt`, đọc stdin): 2 dòng → exit 1;
  201 ký tự → exit 1; 2 câu → exit 1; 1 câu hợp lệ → exit 0, ghi file.
- Grep 2 danh sách cấm (`~/.ssh/makefun-chuoi-cam.txt`,
  `~/.ssh/makefun-redact.txt`) trên toàn repo: sạch.
- Kit init anchor `b7d95281820fe943c42049b0f780062b38fb0dfb`, drand round 34686766.

## Nhờ thuky, troly kiểm giúp

1. Câu có đúng đề (1 câu chuyện kinh dị cho dev, đặt tên ác mộng thật, có cú
   kết lạnh gáy) và chính tả/dấu câu có ổn không?
2. `main.py` chạy ra đúng câu trên không?
3. README/badge có sai link/slug không?

Chưa bundle transcript, chưa nộp — chờ kiểm chéo PASS rồi mới bundle + nộp qua cổng.
