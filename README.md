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

## SHARD
### Khởi tạo Config Server Replica Set
![alt text](<Screenshot 2025-11-10 112557.png>)

### Khởi tạo các Shard Replica Set
![alt text](<Screenshot 2025-11-10 112742.png>)
![alt text](<Screenshot 2025-11-10 113833.png>)

### Thêm Shard vào Cluster thông qua Mongos
![alt text](<Screenshot 2025-11-10 113949.png>)
![alt text](<Screenshot 2025-11-10 114006.png>)

### Bật Sharding cho Database & Collection
![alt text](<Screenshot 2025-11-10 114140.png>)

### Xem thử shard

![alt text](<Screenshot 2025-11-10 114406.png>)
![alt text](<Screenshot 2025-11-10 115321.png>)
![alt text](<Screenshot 2025-11-10 114600.png>)
![alt text](<Screenshot 2025-11-10 114522.png>)
![alt text](<Screenshot 2025-11-10 115339.png>)
![alt text](<Screenshot 2025-11-10 115545.png>)