## 將指定的 $_GET 或是 $_POST 值設定為陣列並驗證必填欄位。  
$data     輸入要被處理的陣列 key 會自動去把對應的 $_GET 或是 $_POST 放入回傳值  
$requred  必填欄位，如果有必填欄位但是沒有值就會直接回傳 false 

``  
getpost_array($data,$requred = array())  
``