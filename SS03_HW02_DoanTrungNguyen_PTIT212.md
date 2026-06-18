## **Nội dung Prompt sau khi tối ưu**

Hãy đóng vai một Giảng viên Java giàu kinh nghiệm, có khả năng giải thích trực quan và dễ hiểu cho sinh viên mới học Java.

Dựa trên đoạn tài liệu về Java Garbage Collection (GC) được cung cấp, hãy thực hiện các yêu cầu sau:

1. Tóm tắt nội dung thành bảng so sánh giữa Young Generation và Old Generation.  
2. Bảng phải có đầy đủ các tiêu chí:  
   * Các vùng con bên trong  
   * Loại đối tượng lưu trữ  
   * Điều kiện kích hoạt GC  
   * Tốc độ thực thi của GC  
3. Chỉ sử dụng thông tin có trong tài liệu được cung cấp.  
4. Sau bảng so sánh, hãy vẽ một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng từ khi được tạo bằng từ khóa new cho đến khi được thăng cấp (promoted) sang Old Generation.  
5. Giải thích ngắn gọn sơ đồ bằng các gạch đầu dòng dễ nhớ.  
6. Trình bày kết quả bằng Markdown rõ ràng, dễ học thuộc và ôn tập.

Tài liệu:

\[Đặt đoạn văn về Java Garbage Collection vào đây\]

---

## **Phản hồi từ AI sau khi chạy thử Prompt tối ưu**

\# Tóm tắt Java Garbage Collection (GC)

\#\# Bảng so sánh Young Generation và Old Generation

| Tiêu chí | Young Generation | Old Generation |

|-----------|-----------------|----------------|

| Các vùng con bên trong | Eden Space, Survivor S0, Survivor S1 | Không đề cập vùng con trong tài liệu |

| Loại đối tượng lưu trữ | Đối tượng mới được tạo và các đối tượng còn sống sau Minor GC | Đối tượng có thời gian sống dài, đã sống sót qua nhiều lần Minor GC |

| Điều kiện kích hoạt GC | Eden Space đầy → Minor GC | Old Generation đầy → Major GC hoặc Full GC |

| Tốc độ thực thi của GC | Nhanh hơn | Chậm hơn đáng kể vì phải quét nhiều bộ nhớ hơn |

| Mức độ ảnh hưởng ứng dụng | Thấp hơn | Có thể gây Stop-the-World, tạm dừng toàn bộ ứng dụng |

\---

\#\# Sơ đồ đường đi của Object trong Heap

          new

           |

           v

     \+-----------+

     |   Eden    |

     \+-----------+

           |

      Minor GC

           |

           v

     \+-----------+

     | Survivor  |

     | S0 / S1   |

     \+-----------+

           |

   Sống sót nhiều lần

           |

           v

     \+-----------+

     |    Old    |

     | Generation|

     \+-----------+

           |

      Full GC

 (khi vùng này đầy)

\---

\#\# Ghi nhớ nhanh

\- Đối tượng mới luôn được tạo trong Eden Space.

\- Eden đầy sẽ kích hoạt Minor GC.

\- Object còn sống sẽ được chuyển sang Survivor.

\- Sau nhiều lần sống sót qua Minor GC, object được Promote lên Old Generation.

\- Old Generation đầy sẽ kích hoạt Major GC hoặc Full GC.

\- Full GC chậm hơn nhiều và có thể làm dừng toàn bộ ứng dụng (Stop-the-World).

Bài làm này áp dụng đầy đủ kỹ thuật tối ưu prompt cho học tập:

* **Role:** Giảng viên Java giàu kinh nghiệm.  
* **Goal:** Tóm tắt và hệ thống hóa kiến thức GC.  
* **Context:** Đoạn tài liệu GC được cung cấp.  
* **Constraint:** Chỉ dùng thông tin trong tài liệu, phải có bảng và sơ đồ ASCII.  
* **Format:** Markdown với bảng so sánh và sơ đồ trực quan.

