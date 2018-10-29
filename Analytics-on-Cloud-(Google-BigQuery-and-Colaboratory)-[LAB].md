>  ดร.ธนชาตย์ ฤทธิ์บำรุง

***
ข้อดีของ Google Cloud คือ scale ง่ายและเร็ว ทำให้ Analyze ได้ง่าย

โดยในคลาสนี้จะสอน Google BigQuery สำหรับการใช้ SQL ในการ Quary และ Google Colaboratory สำหรับการทำ Analytic
อื่นๆใน Google Cloud เช่น Cloud Storage เหมาะสำหรับเก็บข้อมูล Data lake (ข้อมูลทุกอย่าง โดยยังไม่ได้มีจุดหมายชัดเจน) , Cloud SQL เหมาะสำหรับเก็บข้อมูลที่จะใช้เป็น Database ขนาดปกติไม่ใหญ่มาก

**Google BigQuery**
เหมาะสำหรับเก็บ Data Warehouse (ถ้าอะไรที่ไม่ต้องการเร็วมาก สามารถรอในการคำนวนได้ให้ใช้ Hadoop จะดีกว่าเพราะว่า BigQuery มีค่าใช้จ่ายในการใช้งาน)

Database -> เก็บ Transaction รายวัน มีหลาย Table ต้อง join ไม่เหมาะแก่การนำมาวิเคราะห์เพราะต้องใช้เวลานาน
Data Warehouse -> เก็บข้อมูลไว้ทีเดียว เพื่อนำไปใช้ Analyze สามารถดึงข้อมูลได้ไว

flow ข้อมูลที่จะเอาไปวิเคราะห์แบ่งเป็น 2 แบบ
* แบบ Real-time จะยากต่อการนำไปวิเคราะห์เพราะ cleansing ข้อมูลยาก เพราะข้อมูลไหลตลอด
* แบบ Batch Load ยังมีช่วงให้ cleansing ได้ คือมีข้อมูลไหลเข้ามาแล้วมีจุดพักข้อมูลก่อนนำไปวิเคราะห์

ข้อเสนอแนะสำหรับการใช้ BigQuery 
* ต้อง Design ดีๆ เพราะว่าคิดราคาตาม size column เวลาเรา query ทีจะมีค่าใช้จ่าย
* ต้องเขียน SQL ให้เป็น

Tip: จะทำ Analytic อย่าเริ่มจาก Technology ให้ดูลูกค้าก่อน ต้องเข้าใจลูกค้าคิดในรูปแบบมุมมองของลูกค้า และควรมี Business Knowledge

**Google Colab**
เขียน python ในการ Analysis

เวลาทำ k-mean ต้องหา distance ก่อน และที่สำคัญสุดก่อนนำเอาไปคำนวนคือต้องทำให้ค่ามัน standardize data ก่อนคือทำให้ช่วงของค่ามันใกล้เคียงกันก่อนเพื่อที่เวลาเอาไป plot แล้วค่ามันจะได้ไม่กระชาก distance

link สำหรับการทบทวน :
https://medium.com/@thanachart.rit/upload-data-to-google-bigquery-using-google-cloud-sdk-set-up-data-environment-with-supermarket-fc144a0ce4d1


link ของ lab (e-mail:mintkiller9@gmail.com)
https://console.cloud.google.com/bigquery?folder=&hl=th&organizationId=&project=nida-workshop&p=nida-workshop&d=SUPERMARKET&t=TRANSACTIONS&page=table
