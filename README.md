# b2b-saas-revenue-churn-analytics

# B2B SaaS Subscription Revenue, Feature Adoption & Churn Analytics

Phân tích toàn diện doanh thu định kỳ (MRR), hành vi sử dụng tính năng sản phẩm, chất lượng hỗ trợ khách hàng (SLA/CSAT) và nguyên nhân rời bỏ (Churn) trên hệ sinh thái dữ liệu **RavenStack B2B SaaS** (~33.100 bản ghi qua 5 bảng quan hệ) bằng **Excel (Power Query, Advanced Formulas, Pivot Tables & Interactive 3-Page Dashboard)**.

---

## 1. Bối cảnh & Mục tiêu bài toán
Một công ty B2B SaaS đang tăng trưởng nhanh (2023–2024) nhưng đối mặt với tỷ lệ rời bỏ tài khoản **22,00%** (110/500 doanh nghiệp) và khoản hoàn trả trực tiếp lên tới **$779,266** qua 600 sự kiện churn. Dự án tập trung giải quyết 4 câu hỏi cốt lõi:
1. **Doanh thu thực tế (Clean Active MRR)** đang là bao nhiêu sau khi kiểm toán sai lệch dữ liệu giữa CRM và Billing?
2. **Ngành hàng và phân khúc nào** đang có rủi ro rời bỏ và thất thoát tiền hoàn trả cao nhất?
3. **Lỗi tính năng sản phẩm hay tốc độ Support** mới là nguyên nhân gốc rễ khiến khách hàng rời bỏ?
4. Đâu là **tín hiệu cảnh báo sớm** và **kế hoạch hành động** cho từng bộ phận Product, Customer Success và Finance?

---

## 2. Kiến trúc dữ liệu & Quy trình xử lý (Excel ETL)
* **Nguồn dữ liệu:** 5 bảng từ bộ dữ liệu RavenStack B2B SaaS (`ravenstack_accounts` 500 dòng, `ravenstack_subscriptions` 5.000 dòng, `ravenstack_feature_usage` 25.000 dòng, `ravenstack_support_tickets` 2.000 dòng, `ravenstack_churn_events` 600 dòng).
* **Power Query ETL:** Chuẩn hóa định dạng số/ngày (Locale fix), thực hiện `Merge Queries` bảng `feature_usage` (25K dòng) với `subscriptions` theo `subscription_id`, sau đó `Group By` theo `account_id` thành bảng tóm tắt `PQ_Feature_Summary` (500 dòng) và giữ bảng gốc ở chế độ *Connection Only* để tối ưu hiệu năng.
* **Data Modeling bằng công thức động (Master Table `ravenstack_accounts`):** Sử dụng `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `XLOOKUP` và `IFERROR` theo đúng phân cấp dữ liệu (`1 → N` và `1 ↔ 1`) nhằm tránh nhân bản dòng khi tổng hợp.

---

## 3. Phát hiện kiểm toán dữ liệu quan trọng (Data Quality Audit)
Khi đối chiếu chéo trạng thái tài khoản ở bảng cha (`ravenstack_accounts`) với hợp đồng ở bảng con (`ravenstack_subscriptions`), phát hiện lỗ hổng đồng bộ CRM–Billing:
* Có tới **850 hợp đồng trả phí (88,0% MRR của nhóm churn)** dưới **110 tài khoản đã rời bỏ** (`accounts[churn_flag] = TRUE`) vẫn bị để trống `end_date` và gắn cờ `churn_flag = FALSE` ở bảng con — tương đương **$2,073,153 ($2.07M) doanh thu ảo**.
* Nếu lọc trực tiếp trên bảng `subscriptions` mà không khóa theo `accounts[churn_flag]`, báo cáo thô sẽ khai khống Active MRR lên **$10,159,608** thay vì con số thực tế **$8,086,455** (**sai lệch +25,6%**).
* Tách bạch rõ **Gross New MRR đã ký trong lịch sử ($11,338,747)** và **Clean Active MRR hiện tại ($8,086,455)** — phần chênh lệch **$3,25M** gồm **$2,36M** từ 110 tài khoản đã churn hoàn toàn và **$0,90M** từ 310 hợp đồng đã hủy của nhóm tài khoản vẫn đang Active (*Partial Churn*).

---

## 4. Kết quả phân tích & Business Insights

| Chỉ số chính (KPI) | Giá trị | Ghi chú |
| :--- | :---: | :--- |
| **Total Accounts / Account Churn Rate** | **500 / 22.00%** | 390 Active vs. 110 Churned |
| **Clean Active MRR** | **$8,086,455** | Đã loại bỏ $2.07M hợp đồng zombie |
| **Gross New MRR Signed (2023–2024)** | **$11,338,747** | Avg Deal Size tăng từ $1,543 lên $2,842 |
| **Total Refund (600 Events)** | **$779,266** | Active chiếm 71% ($553.5K) — Partial Churn |
| **System Error Rate** | **5.63%** | 14,107 lỗi / 250,525 lượt dùng |
| **Support SLA & CSAT** | **88.56 mins / 36.24 hrs / 3.96** | Escalation Rate: **4.75%** |

### Phát hiện cốt lõi theo phân khúc & hành vi:
1. **Cross-tab `Industry × Reason Code` bác bỏ giả thuyết đồng nhất:**
   * **DevTools** có tỷ lệ rời bỏ cao nhất (**30,97%**) nhưng tổng tiền hoàn thấp nhất (**$113,0K**) — nguyên nhân chính đến từ **Support ($37,2K)**, **Budget ($26,8K)** và **Pricing ($24,2K)** chứ không phải lỗi tính năng ($15,9K).
   * **FinTech ($75,7K)** và **Cybersecurity ($58,6K)** mới là 2 ngành chiếm **72%** tổng tiền hoàn do **Features ($186,5K)**; đồng thời Top 5 tính năng lỗi cao nhất (`feature_4, 9, 26, 16, 18`) dao động từ **6,31% – 6,56%**.
   * **FinTech ($67,5K)** và **EdTech ($60,4K)** chiếm **74%** khoản hoàn trả không rõ nguyên nhân (**Unknown $173,3K**); trong khi **HealthTech ($49,9K)** và **EdTech ($42,4K)** dẫn đầu nhóm mất khách sang **Competitor**.
2. **Rời bỏ im lặng & Partial Churn:** **91%** sự kiện churn diễn ra không qua bước hạ cấp (`Silent Churn`), và **21%** thậm chí đã nâng cấp gói trước khi rời bỏ. Tài khoản đang **Active** tạo ra **71% ($553,5K)** tổng tiền hoàn trả.
3. **Loại trừ giả thuyết tốc độ Support:** Nhóm Churn có thời gian phản hồi lần đầu (**84,9m vs 89,6m**), xử lý (**35,5h vs 36,5h**) và **CSAT (4,00 vs 3,95)** tương đương hoặc nhanh hơn nhẹ so với nhóm Active — chứng tỏ tốc độ SLA tổng thể không phải nguyên nhân chính.

---

## 5. Đề xuất hành động (Executive Action Plan)
* **Product & Segment:** Ưu tiên vá Top 5–10 tính năng lỗi cao (`feature_4, 9, 26, 16, 18`) cho nhóm FinTech & Cybersecurity; nâng cấp hỗ trợ kỹ thuật chuyên sâu và thiết kế gói giá linh hoạt cho DevTools.
* **Customer Success:** Bắt buộc chọn lý do rời bỏ trên giao diện hủy gói (tập trung FinTech & EdTech để xóa điểm mù $173,3K Unknown); thiết lập cảnh báo sớm khi mức sử dụng giảm sau khi nâng cấp gói.
* **Data & Finance:** Tự động đồng bộ đóng `end_date` trên hệ thống Billing ngay khi `accounts[churn_flag] = TRUE`; dịch chuyển ngân sách giữ chân từ Support đại trà sang Product & CS.

---

## 6. Giao diện Dashboard 3 trang
*(Sau khi đẩy file lên GitHub, bạn chụp 3 ảnh PNG sắc nét của 3 trang Dashboard bỏ vào thư mục `images/` và gắn link vào đây)*
* **Page 1 — Revenue & Churn Executive Overview:** Theo dõi Active MRR, Churn theo ngành/gói cước, Gross New MRR Trend và Slicers động.
* **Page 2 — Product Quality & Churn Root-Cause Diagnostics:** Heatmap `Industry × Reason`, Partial Churn, Pre-Churn Signals và Top 10 Features lỗi cao nhất.
* **Page 3 — Support Diagnostics & Executive Action Plan:** Đối chiếu SLA/CSAT theo trạng thái & mức độ ưu tiên, kèm 3 hộp kế hoạch hành động.
