# DAT2061 – Assignment: Tử vong theo tuần (STMF)

Trực quan hóa biến động tử vong theo tuần tại 36 quốc gia và vùng lãnh thổ: tử vong có theo mùa không, nhóm tuổi nào có tỷ suất cao nhất, các quốc gia khác nhau ra sao, giai đoạn từ 2020 khác gì trước đó.

Đây là khung bài cho sinh viên. Yêu cầu đầy đủ nằm trong [De_bai.pdf](De_bai.pdf); nếu README và đề khác nhau thì làm theo đề.

## Các file trong repo

| File | Nội dung |
|---|---|
| [ASM_STMF.ipynb](ASM_STMF.ipynb) | **Bài làm của bạn**, có 40 TODO cần hoàn thành |
| [PowerBI/python_visual.py](PowerBI/python_visual.py) | Khung mã cho Python visual (Y2-03) |
| `stmf.csv` | Dữ liệu STMF, bản HMD cập nhật 01/09/2025 (131.202 dòng). Không sửa file này |
| `ban_do_the_gioi.geojson` | Bản đồ nền Natural Earth, dùng ở Y1-03 |
| `requirements.txt` | Các thư viện cần cài |

## Cài đặt

Cần Python 3.13 và Power BI Desktop (cho Y2-03). Mở terminal trong thư mục repo:

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook ASM_STMF.ipynb
```

Có thể mở notebook bằng VS Code thay cho lệnh cuối, rồi chọn kernel `.venv`.

## Cách làm

1. Điền họ tên, MSSV, lớp ở đầu notebook.
2. Làm lần lượt từ trên xuống, vì phần sau dùng kết quả của phần trước. Chọn tối thiểu 5 quốc gia thuộc ít nhất 3 khu vực, có ít nhất một nước Nam bán cầu, dùng thống nhất trong toàn bài.
3. Ô mã có TODO: viết mã theo gợi ý. Ô nhận xét có TODO: trả lời từng câu hỏi, kèm số liệu cụ thể.
4. Chạy ô **Tự kiểm tra** sau mỗi bước xử lý dữ liệu. Khi còn `[CHƯA ĐẠT]`, hãy sửa trước khi vẽ tiếp.
5. Xong phần nào thì xóa dòng TODO của phần đó và commit.

Notebook ban đầu chạy **Run All** không báo lỗi; các ô kiểm tra sẽ ghi `[CHƯA LÀM hoặc LỖI]` cho đến khi bạn hoàn thành.

## Danh sách TODO

| Số | Yêu cầu | Loại | Nội dung |
|---|---|---|---|
| 01 | Chuẩn bị | Mã | Đọc dữ liệu và chọn quốc gia |
| 02 | Chuẩn bị | Nhận xét | Giải thích cách chọn quốc gia |
| 03 | Y1-01 | Mã | Histogram số ca mỗi tuần của từng quốc gia |
| 04 | Y1-01 | Nhận xét | Nhận xét cho kết quả của TODO 03 |
| 05 | Y1-01 | Mã | Box plot số ca mỗi tuần theo năm và danh sách outlier |
| 06 | Y1-01 | Nhận xét | Nhận xét cho kết quả của TODO 05 |
| 07 | Y1-01 | Mã | Density plot của tỷ suất tử vong |
| 08 | Y1-01 | Nhận xét | Nhận xét cho kết quả của TODO 07 |
| 09 | Y1-02 | Mã | Số ca theo tuần và theo tháng |
| 10 | Y1-02 | Nhận xét | Nhận xét cho kết quả của TODO 09 |
| 11 | Y1-02 | Mã | Xu hướng dài hạn và so sánh trước, từ năm 2020 |
| 12 | Y1-02 | Nhận xét | Nhận xét cho kết quả của TODO 11 |
| 13 | Y1-02 | Mã | Các năm chồng lên nhau và seasonal_decompose |
| 14 | Y1-02 | Nhận xét | Nhận xét cho kết quả của TODO 13 |
| 15 | Y1-03 | Mã | Tỷ trọng ca tử vong từ 65 tuổi |
| 16 | Y1-03 | Nhận xét | Nhận xét cho kết quả của TODO 15 |
| 17 | Y1-03 | Mã | Số ca và tỷ suất theo nhóm tuổi |
| 18 | Y1-03 | Nhận xét | Nhận xét cho kết quả của TODO 17 |
| 19 | Y1-03 | Mã | Hàm tính tỷ suất chung và bản đồ năm 2019 |
| 20 | Y1-03 | Nhận xét | Nhận xét cho kết quả của TODO 19 |
| 21 | Y1-03 | Mã | Tỷ suất tử vong theo khu vực |
| 22 | Y1-03 | Nhận xét | Nhận xét cho kết quả của TODO 21 |
| 23 | Y1-03 | Nhận xét | Kết luận Giai đoạn 1 |
| 24 | Y2-01 | Mã | Violin tỷ suất tử vong theo quốc gia |
| 25 | Y2-01 | Nhận xét | Nhận xét cho kết quả của TODO 24 |
| 26 | Y2-01 | Mã | Tính chênh lệch và vẽ heatmap |
| 27 | Y2-01 | Nhận xét | Nhận xét cho kết quả của TODO 26 |
| 28 | Y2-01 | Mã | Biểu đồ radial theo nhóm tuổi |
| 29 | Y2-01 | Nhận xét | Nhận xét cho kết quả của TODO 28 |
| 30 | Y2-02 | Mã | Hàm vẽ đường tương tác |
| 31 | Y2-02 | Nhận xét | Nhận xét cho kết quả của TODO 30 |
| 32 | Y2-02 | Mã | Bản đồ tương tác chọn được năm |
| 33 | Y2-02 | Nhận xét | Nhận xét cho kết quả của TODO 32 |
| 34 | Y2-02 | Mã | Hàm vẽ violin theo khu vực |
| 35 | Y2-02 | Nhận xét | Nhận xét cho kết quả của TODO 34 |
| 36 | Y2-02 | Mã | Ba callback của ứng dụng Dash |
| 37 | Y2-03 | Mã | Xuất dữ liệu cho Power BI |
| 38 | Y2-03 | Power BI | Trang báo cáo Power BI |
| 39 | Y2-03 | Nhận xét | Nhận xét cho kết quả của TODO 38 |
| 40 | Y2-03 | Nhận xét | Kết luận Giai đoạn 2 |

## Trước khi nộp

- [ ] Đã **Restart Kernel**, **Run All**, không có lỗi, đã lưu kèm kết quả
- [ ] `CHAY_DASH = False`
- [ ] Đã xóa mọi TODO có đánh số trong notebook và dòng TODO trong `python_visual.py`
- [ ] Mỗi biểu đồ có tên, tên trục, đơn vị và nhận xét kèm số liệu
- [ ] Có `PowerBI/BaoCao_STMF.pbix` và `PowerBI/stmf_powerbi.csv`
- [ ] File zip dưới 50 MB và không chứa thư mục `.venv`

Nộp file zip lên hệ thống theo quy định trong đề. Nội dung lấy từ nguồn khác phải đặt trong dấu nháy kép, in nghiêng và ghi rõ nguồn.

## Nguồn dữ liệu

*"Human Mortality Database. Short-term Mortality Fluctuations (STMF) data series. Max Planck Institute for Demographic Research (Germany) and University of California, Berkeley (USA). www.mortality.org"*. Giấy phép dữ liệu: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Bản đồ nền: [Natural Earth](https://www.naturalearthdata.com/), phạm vi công cộng.
