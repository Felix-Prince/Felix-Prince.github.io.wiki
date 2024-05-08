```rust

struct Book {
    // 书名
    book_name: String,
    // 作者
    author: String,
    // 是否在库
    is_store: bool
}

struct Library {
   books: Vec<Book>
}

impl Library {
    fn list_book(&self){
        for book in self.books.iter() {
            println!("book:{0}\tauthor:{2}\tisStore:{1}", book.book_name, book.is_store,book.author);
        }
    }
    fn add_book(&mut self, new_book: Book){
        self.books.push(new_book);
    }
    fn lend_book(&mut self, book_name:&str){
        for book in self.books.iter_mut() {
            if book.book_name == book_name {
                book.is_store = false;
                break;
            }
        }
    }
    fn return_book(&mut self, book_name: &str){
        for book in self.books.iter_mut() {
            if book.book_name == book_name {
                book.is_store = true;
                break;
            }
        }
    }
}


fn main() {
    let mut library = Library {
        books: Vec::new()
    };

    library.add_book(Book {book_name: String::from("bookName1"), author: String::from("zhangsan"),is_store: true });
    library.add_book(Book {book_name: String::from("bookName2"), author: String::from("lisi"),is_store: true });
    library.add_book(Book {book_name: String::from("bookName3"), author: String::from("wangwu"),is_store: true });


    library.lend_book("bookName2");

    library.lend_book("bookName3");


    library.list_book();

    library.return_book("bookName3");

    library.list_book();

    
    println!("Hello, world!");
}

```