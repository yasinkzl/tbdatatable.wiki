## Kullanışlı ve Basit Datatable(Veritablosu)
Veritablosunun veri kaynağını 3 yöntemle oluşturabilirsiniz. 
### Birinci Yöntem: Elle Veri Kaynağını Oluşturmak
Verileriniz çok değilse iki boyutlu bir dizinin verilerini atayarak belirleyebilirsiniz.
`$("#dataTableArray").dataTable({
    init:{
	dataSource:[[1,"Yasin",30,"Ben"],[2,"Berken",1,"Oğlum"]]
    }
});`
### İkinci Yöntem: XML Dosyasından Veri Kaynağını Oluşturmak
XML dosyasıyla verilerinizi oluşturduysanız aşağıdaki örnek kod ile verilerinizi veri kaynağına aktarabilirsiniz.
`$("#dataTableXml").dataTable({
	init:{
	    dataXML:"data.xml",// XML veri kaynağı
	}
});`
### Üçüncü Yöntem: Veritabanından Veri Kaynağını Oluşturmak
Eğer verileriniz bir MYSQL veritabanındaysa bu yöntemi kullanabilirsiniz. Bu yöntem için öncelikle dt.php dosyasında veritabanı bağlantı bilgilerini belirtmelisiniz. Sonra demo.php dosyasındaki sql sorgusuna benzer yöntemle sql sorgulamalarınızı yazmalısınız. Aşağıdaki kod ile verileriniz veri kaynağına aktarabilirsiniz.
`$("#dataTableServer").dataTable({
	init:{
		dataServer:"demo.php"
	}
});`