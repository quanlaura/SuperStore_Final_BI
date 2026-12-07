# Superstore BI — TMQ + TVT

Bài tập lớn môn **Trí tuệ kinh doanh — 2627I_INT3225_1**.

Dự án phân tích dữ liệu bán lẻ Sample Superstore bằng **Power BI và Python**, từ chuẩn hóa dữ liệu, xây dựng mô hình sao đến phân tích hiệu quả kinh doanh, phân khúc khách hàng, dự báo và mô phỏng chính sách chiết khấu.

## 1. Mục tiêu

- Phân tích tăng trưởng doanh thu và chất lượng lợi nhuận theo thời gian, sản phẩm, khu vực và khách hàng.
- Xác định các nhóm giao dịch lỗ và đánh giá mối liên hệ với mức chiết khấu.
- Phân khúc khách hàng bằng RFM và KMeans; tìm luật mua kèm bằng Apriori.
- Dự báo doanh thu năm 2018 bằng Holt-Winters, ước tính lợi nhuận bằng XGBoost.
- So sánh các kịch bản chiết khấu và xây dựng khuyến nghị, kế hoạch hành động có KPI theo dõi.

## 2. Dữ liệu và công nghệ

| Nội dung | Thông tin |
| --- | --- |
| Dữ liệu đầu vào | `Sample - Superstore.csv` |
| Giai đoạn lịch sử | 2014–2017 |
| Quy mô | 9.994 dòng giao dịch, 5.009 đơn hàng, 793 khách hàng |
| Phạm vi | Bán lẻ tại Mỹ; 3 ngành hàng và 4 vùng kinh doanh |
| Đơn vị tiền tệ | USD |
| Xử lý và trực quan hóa | Power Query, DAX, Power BI Desktop |
| Phân tích bằng Python | pandas, NumPy, scikit-learn, statsmodels, XGBoost |

Mô tả các trường dữ liệu nằm trong [DataOverview.md](DataOverview.md).

## 3. Cấu trúc thư mục

```text
Final_TTKD/
├── Final_TTKD.pbix
├── Final_TTKD.pdf
├── Superstore BI - Bài trình bày TMQ+TVT.pptx
├── Sample - Superstore.csv
├── DataOverview.md
├── README.md
├── LICENSE
└── ML/
    ├── notebooks/
    │   ├── 01_RFM_Segmentation.ipynb
    │   ├── 02_Sales_Forecast.ipynb
    │   ├── 03_Operations_CrossSell.ipynb
    │   └── 04_Strategy_Lab.ipynb
    ├── outputs/
    ├── forecast_outputs/
    ├── ops_cross_sell_outputs/
    └── strategy_outputs/
```

- **PBIX:** báo cáo Power BI tương tác, mô hình dữ liệu và các phép tính DAX.
- **PDF:** bản xuất các trang dashboard để xem nhanh.
- **PPTX:** bài trình bày của nhóm.
- **ML:** notebook và các bảng kết quả phục vụ báo cáo.

## 4. Pipeline

```text
Sample - Superstore.csv
    → Power Query: chuẩn hóa ngày, số, văn bản và Postal Code Clean
    → Mô hình sao: FactSales và các bảng chiều
    → DAX: doanh thu, lợi nhuận, đơn hàng, tỷ lệ lỗ và chỉ tiêu phân tích
    → Dashboard phân tích kinh doanh

CSV nguồn + Python
    → RFM / Apriori / Holt-Winters / XGBoost
    → Các bảng kết quả CSV
    → Power BI: phân khúc, dự báo, mô phỏng và khuyến nghị
```

Mô hình trung tâm gồm `FactSales`, `DimCustomer`, `DimProduct`, `DimLocation`, `DimShipMode` và `DimDate`. Các bảng kết quả Python được bổ sung cho từng nội dung phân tích.

## 5. Mở báo cáo Power BI

1. Giữ file CSV và thư mục `ML` trong cùng thư mục gốc với `Final_TTKD.pbix`.
2. Mở `Final_TTKD.pbix` bằng **Power BI Desktop**.
3. Chọn **Transform data**, chọn tham số **`pRootFolder`** và đặt **Current Value** thành đường dẫn thư mục dự án. Ví dụ trên máy hiện tại:

   ```text
   D:\DATA\Final_TTKD\
   ```

   Giữ dấu `\` ở cuối đường dẫn. Khi chuyển dự án sang máy khác, cập nhật tham số này theo vị trí mới.

4. Chọn **Close & Apply**. Nếu xuất hiện hộp **Privacy levels**, chọn mức phù hợp cho các nguồn dữ liệu rồi tiếp tục nạp.
5. Chọn **Refresh**, kiểm tra trang **Data Quality** và lưu báo cáo.

Nếu gặp `DataSource.NotFound`, kiểm tra lại `pRootFolder`, tên `Sample - Superstore.csv` và các thư mục kết quả trong `ML`.

### Các trang dashboard

| Trang | Nội dung chính |
| --- | --- |
| Overview | Doanh thu, lợi nhuận, biên lợi nhuận và đơn hàng lỗ |
| Sales Trend | Xu hướng, mùa vụ và tăng trưởng doanh thu |
| Product Profitability | Hiệu quả nhóm hàng, sản phẩm và danh mục |
| Discount Lab | Mức giảm giá, rủi ro thua lỗ và mô phỏng chiết khấu |
| Regional Performance | Hiệu quả vùng, bang và nhóm giao dịch gây lỗ |
| Customer Analysis | Giá trị khách hàng, nhóm khách lỗ và whale curve |
| RFM Segments | Phân khúc RFM, đặc điểm cụm và chu kỳ mua |
| Sales Forecast | Dự báo doanh thu, lợi nhuận và so sánh mục tiêu |
| Operations & Cross-sell | Thời gian trước xuất hàng và luật mua kèm |
| Recommendations & Strategy Lab | Khuyến nghị, kế hoạch hành động và kịch bản chính sách |
| Data Quality | Đối soát dữ liệu và kiểm tra chất lượng mô hình |

Báo cáo có thêm hai trang ẩn: `TT Safe Discount` dùng làm tooltip và `Loss Drill-down` dùng để phân tích chi tiết giao dịch lỗ.

## 6. Chạy notebook

Mở thư mục dự án bằng VS Code hoặc Jupyter, chọn môi trường Python và cài các thư viện:

```bash
python -m pip install numpy pandas scikit-learn statsmodels xgboost threadpoolctl ipython jupyter
```

Chạy lần lượt các cell từ trên xuống trong từng notebook:

| Notebook | Phương pháp và kết quả |
| --- | --- |
| [01_RFM_Segmentation.ipynb](ML/notebooks/01_RFM_Segmentation.ipynb) | Tính RFM, chuẩn hóa đặc trưng, chọn số cụm KMeans và mô tả phân khúc |
| [02_Sales_Forecast.ipynb](ML/notebooks/02_Sales_Forecast.ipynb) | Holt-Winters dự báo Sales; XGBoost ước tính Profit; đánh giá với baseline |
| [03_Operations_CrossSell.ipynb](ML/notebooks/03_Operations_CrossSell.ipynb) | Tổng hợp đơn hàng, thời gian trước xuất hàng và luật Apriori |
| [04_Strategy_Lab.ipynb](ML/notebooks/04_Strategy_Lab.ipynb) | Mô phỏng trần giảm giá, mức giảm lượng bán và so sánh Accounting với XGBoost |

Notebook tự tìm thư mục gốc từ vị trí đang chạy; thư mục gốc cần chứa CSV nguồn và `ML`. Khi chạy trên Colab, tải lên cả CSV và các thư mục đầu vào cần thiết, giữ cấu trúc tương ứng.

Kết quả chạy mới được ghi vào `ML/notebooks/review_outputs/`. Power BI sử dụng các CSV đã có trong `ML/outputs/`, `ML/forecast_outputs/`, `ML/ops_cross_sell_outputs/` và `ML/strategy_outputs/`.

**Strategy Lab** mặc định đọc kết quả tham chiếu từ `ML/forecast_outputs/`. Khi tái lập toàn bộ từ đầu, chạy notebook 02 trước; để dùng kết quả vừa chạy cho notebook 04, đặt `FORECAST_DIR = REVIEW_ROOT / "forecast_outputs"` trong cell chạy phân tích. Muốn cập nhật dashboard, đối chiếu kết quả rồi thay các CSV tương ứng trong thư mục Power BI đang sử dụng và chọn **Refresh**.

## 7. Một số kết quả chính

| Chỉ tiêu | Kết quả |
| --- | --- |
| Doanh thu lịch sử 2014–2017 | 2.297.200,86 USD |
| Lợi nhuận lịch sử 2014–2017 | 286.397,02 USD |
| Biên lợi nhuận | 12,47% |
| Đơn hàng lỗ | 1.022 / 5.009 đơn, tương đương 20,40% |
| Phân khúc RFM | 2 cụm; C1 có 509 khách và đóng góp 85,36% doanh thu |
| Luật mua kèm | 58 luật cặp có Lift > 1 |
| Doanh thu dự báo 2018, kịch bản Base | 777.722,76 USD |

Các mô hình dự báo được học trên 2014–2016, kiểm tra trên 2017, sau đó huấn luyện lại trên 2014–2017 để lập dự báo 2018. MAPE của Holt-Winters khoảng **20,77%**, so với **24,52%** của Seasonal Naive. MAE của XGBoost khoảng **21,92 USD/dòng**, so với **39,63 USD/dòng** của baseline biên lợi nhuận theo nhóm hàng.

## 8. Phạm vi diễn giải

- **Đơn lỗ** được tính sau khi cộng Profit theo `Order ID`; tỷ lệ này khác với tỷ lệ dòng giao dịch lỗ.
- **Thời gian trước xuất hàng** là khoảng cách từ `Order Date` đến `Ship Date`, không phải thời gian khách nhận hàng.
- **RFM** mô tả hành vi tại thời điểm chốt; **Apriori** tìm các nhóm hàng thường xuất hiện cùng đơn.
- **Strategy Lab** sử dụng giả định giảm lượng bán và chi phí suy ra từ `Sales − Profit`. Kết quả là mô phỏng để lựa chọn thử nghiệm, chưa phải lợi nhuận tăng thêm đã thực hiện.
- Kịch bản Downside/Upside ±10% là giả định sản lượng, không phải khoảng dự báo 95%. Không cộng kết quả của hai phương pháp Accounting và XGBoost hoặc cộng mô phỏng lịch sử vào dự báo 2018.

## 9. Giấy phép

Giấy phép mã nguồn được ghi trong [LICENSE](LICENSE). Thông tin mô tả và nguồn bộ dữ liệu được trình bày trong [DataOverview.md](DataOverview.md).
