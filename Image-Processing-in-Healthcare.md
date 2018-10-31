ดร.รัตน์ชัยนันท์ ธรรมสุจริต
***
Medical Imaging<br>
ภาพจาก CT scan ,MRI scan ,PET scan ,X-ray etc. 

Image เป็น Unstracture Data ดังนั้นจึงแปลค่าจากภาพให้เป็น Matrix โดยขึ้นอยู่กับ bit โดยภาพสีจะเป็น Matrix 3 อันซ้อนกัน (RGB)


Image Processing Techniques<br>
* ทำ Contrast Stretching ปรับ Dynamic range if gray levels
* Intensity Histogram ทำ Enhanced Image  ใช้กับ Binary Image
โดยเป็นการเอา matrix เข้าไประบาย บน matrix ต้นแบบ (เหมือนเอาไปเข้าสมการ(Convolutional Operator) ทำให้ได้ matrix ใหม่ โดยมาก matrix ใหม่จะมีขนาดเล็กลงกว่าเดิม สามารถแก้ไขได้โดยการ Padding ภาพออกไป)
* Edge Detection นิยมใช้ในการสร้างขอบให้รูป
* multiple step spatial enhancement ใช้หลายภาพมารวมกันจนได้ output ที่ต้องการ


Partitioning<br>
* Image Segmentation<br>
|____Active Contour ใช้สร้างเส้นไปตามขอบของรูปที่ไม่ใช่รูปทรงทางคณิตศาสตร์

Task<br>
* Denoising<br>
|____median filter

Transformation<br>
* Negative Transformation<br>
|____ตัวอย่างจากภาพ Mammogram ใช้สูตร S = (L-1)-r โดย L คือ 2k (k = bit ของรูป)


Case study 1<br>
ปัญหา Mycology Laboratory Location ในไทยมีน้อย มีเพียง 4 แห่งในกรุงเทพ ทำให้บางโรคที่ต้องแข่งกับเวลาการส่งไปมาทำให้ช้าเกินไป จึงสร้าง Model ที่เอาไว้ Predict จากภาพว่าเชื้อที่ส่งมาเป็นตัวไหน โดยส่งรูปเข้าไปให้มัน verify ออกมาแล้วส่งข้อมูลกลับทันที ทำให้รวดเร็วขึ้น ปัจจุบันใช้งานได้ 90%

Case study 2<br>
ประเมินอายุของเด็กจากกระดูก เพื่อวินิจฉัยโรคที่เกี่ยวกับ growth disorder โดยเอาภาพ X-ray กระดูกจากข้อมือซ้ายมาใช้งาน ตัดภาพโดยใช้ Histogram แล้วสร้างเส้นขึ้นมาจาก edge detection มาช่วยในการคำนวนหา pixer ภายในเพื่อดุอัตราส่วนการเจริญของกระดูกเป็นต้น

Case study 3<br>
นอกจากนี้ยังมีการใช้ Deep learning ในการดูผื่นแพ้ โดยดูว่าผู้ป่วยมีพื้นเพมาจากที่ไหนอยู่ภูมิภาคไหน เป็นคนชาติใด เพราะคนแต่ละคนไม่เหมือนกัน

Case study 4<br>
ดูว่าจากยีนของพ่อแม่ว่าลูกมีโอกาสเป็นโรคอะไรบ้าง ที่เกิดจากยีนผิดปกติ 

Case study 5<br>
เอาไปใช้กับ Neuroscientist หา Surface ของ Gray matter ของสมองโดยเขียนจาก trianglelization

Case study 6<br>
Cancer dianotics เพราะเครื่องสั่งจากต่างประเทศมันแพงเลยหาทางทำเอง โดย Detact จากรูปภาพแล้ว contour ให้ดูเพื่อนำไปวินิฉัย

Case study 7<br>
HIV -> หาวิธีการที่ไวรัสเกาะเซลล์โดยการสร้าง Model จำลองของไวรัสจากกล้องจุลทรรศน์ electron โดยการใช้ Image registration หมุนแล้ววัด Distance แล้วเอามาสร้างเป็น object

การทำงานกับด้าน Healthcare นั้นจำเป็นที่จะต้องมีความรู้ของด้านการแพทย์อยู่ด้วย เพราะว่าผลลัพธ์ทุกอย่างนั้นจะต้องมีความแม่นยำมาก อย่าให้มีความผิดพลาดเพราะเกี่ยวข้องกับชีวิตคน
