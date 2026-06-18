1. Đáp án lựa chọn: Phương án B

2. Phân tích lập luận lý do chọn
Trách nhiệm học thuật và năng lực kiểm duyệt (Lesson 5): Người học không được coi AI là thực thể "luôn luôn đúng". Khi sử dụng mã nguồn do AI sinh ra, lập trình viên bắt buộc phải đóng vai trò là "người gác cổng", có trách nhiệm kiểm chứng tính đúng đắn của thuật toán trước khi nghiệm thu hoặc nộp bài.

Tiêu chuẩn kỹ thuật thực tế: Trong ngành phần mềm và đặc biệt là lĩnh vực Fintech/Tài chính, việc sử dụng double hay float cho các phép tính tiền tệ là một lỗi nghiêm trọng (Critical Bug) vì bản chất hệ nhị phân của chúng gây ra sai số làm tròn. Việc chủ động tra cứu và áp dụng lớp BigDecimal kết hợp RoundingMode (như HALF_UP) là giải pháp chuẩn xác duy nhất để đảm bảo tính toàn vẹn dữ liệu tiền tệ trong môi trường Production thực tế. Ngoài ra, việc tự viết hàm main để thử nghiệm các giá trị biên thể hiện tư duy thiết kế phần mềm bền vững.

3. Nhược điểm và hành vi vi phạm ở các phương án còn lại
Phương án A (Vi phạm nghiêm trọng):

Hành vi: Copy-paste mù quáng mà không hiểu bản chất mã nguồn.

Hậu quả: Vi phạm nguyên tắc liêm chính học thuật và lười tư duy. Dù hệ thống chấm bài tự động (vốn thường dùng test case đơn giản) có thể bỏ sót lỗi, nhưng đoạn mã này sẽ phá hủy hệ thống tài chính thật khi đưa vào vận hành thực tế do sai số tích lũy lớn.

Phương án C (Sai lệch kỹ thuật):

Hành vi: Suy đoán vô căn cứ và né tránh việc tra cứu tài liệu.

Hậu quả: Việc đổi sang kiểu float không những không sửa được lỗi làm tròn nhị phân mà còn làm cho sai số xuất hiện sớm hơn và nghiêm trọng hơn do float có độ chính xác thấp hơn double (32 bit so với 64 bit).