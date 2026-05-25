# Báo cáo bài tập 1

````
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import java.util.ArrayList;
import java.util.List;

@RestController
public class ProductController {
    static class Product {
        private String id; private String name; private double price;
        public Product(String id, String name, double price) { this.id = id; this.name = name; this.price = price; }
        public String getId() { return id; }
        public void setId(String id) { this.id = id; }
        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
        public double getPrice() { return price; }
        public void setPrice(double price) { this.price = price; }
    }

    @GetMapping("/hot-products")
    public String getHotProducts() {
        List<Product> products = new ArrayList<>();
        products.add(new Product("HP001", "Áo thun 'Code is Life'", 199.000));
        products.add(new Product("HP002", "Móc khóa 'Bug Free'", 99.000));
        // Giả sử muốn trả về JSON nhưng lại quên chuyển đổi
        return products.toString(); // <--- Lỗi logic ở đây
    }
}
````

- Lỗi do kiểu dữ liệu trả về đang là String -> trả về sai định dạng không phải định dạng JSON -> lỗi, và return cũng ép kiểu về chuỗi, mình nên đổi thành ResponseEntity và dùng ResponseEntity.ok() để xử lý

