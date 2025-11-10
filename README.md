## REPLICATION

## Khởi tạo replica set
![alt text](<Screenshot 2025-11-10 105439.png>)
--
Mongo1 là PRIMARY, Mongo2 và 3 là SECONDARY
![alt text](<Screenshot 2025-11-10 105521.png>)
![alt text](<Screenshot 2025-11-10 105533.png>) 

## TEST REPLICA

### Insert users in PRIMARY
![alt text](<Screenshot 2025-11-10 105619.png>)

### User được replica ở mongo2-SECONDARY
![alt text](<Screenshot 2025-11-10 110243.png>)

### Kiểm tra FAILOVER

Xóa PRIMARY-mongo1
![alt text](<Screenshot 2025-11-10 110453.png>)
--
Mongo2 trở thành PRIMARY
![alt text](<Screenshot 2025-11-10 110502.png>)

--
Test ghi & đọc sau failover
![alt text](<Screenshot 2025-11-10 110601.png>)
--> cả record cũ Bob và record mới Alice, chứng tỏ replication vẫn hoạt động sau failover.