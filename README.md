#include #include using namespace std; struct Book { int id; string title; string author; }; const int MAX = 100; Book* books = NULL; int totalBooks = 0; int capacity = 2; 
int deletedStack[MAX]; int top = -1; string intToStr(int num) { if (num == 0) return "0"; string str = ""; bool isNegative = false; if (num < 0) { isNegative = true; num = -num;
} while (num > 0) { char digit = (num % 10) + '0'; str = digit + str; num /= 10; } if (isNegative) str = '-' + str; return str; } void resizeArray() { capacity = capacity * 2;
Book* newBooks = new Book[capacity]; for (int i = 0; i < totalBooks; i++) { newBooks[i] = books[i]; } delete[] books; books = newBooks; } void push(int id) { if (top < MAX - 1) 
{ top++; deletedStack[top] = id; } }
int pop() { if (top >= 0) { int id = deletedStack[top]; top--; return id; } else { return -1; } } void addBook() { if (totalBooks == capacity) { resizeArray(); } 
Book* b = &books[totalBooks]; cout << "Enter Book ID: "; cin >> b->id; cin.ignore(); cout << "Enter Book Title: "; getline(cin, b->title); cout << "Enter Book Author: "; 
getline(cin, b->author); totalBooks++; cout << "Book added successfully!\n"; } void deleteBook() { int id; cout << "Enter Book ID to delete: "; cin >> id; int found = 0; 
for (int i = 0; i < totalBooks; i++) { if (books[i].id == id) { push(id); for (int j = i; j < totalBooks - 1; j++) { books[j] = books[j + 1]; } totalBooks--; 
cout << "Book deleted successfully.\n"; found = 1; break; } } if (found == 0) { cout << "Book not found.\n"; } } void undoDelete() { int id = pop(); 
if (id == -1) { cout << "No book to undo.\n"; return; } if (totalBooks == capacity) { resizeArray(); } books[totalBooks].id = id; cin.ignore(); 
cout << "Enter Title for Book ID " << id << ": "; getline(cin, books[totalBooks].title); cout << "Enter Author: "; getline(cin, books[totalBooks].author); totalBooks++; 
cout << "Undo delete successful!\n"; } void searchBook() { int id; cout << "Enter Book ID to search: "; cin >> id; int found = 0; for (int i = 0; i < totalBooks; i++) 
{ if (books[i].id == id) { cout << "Book Found:\n"; cout << "ID: " << books[i].id << endl; cout << "Title: " << books[i].title << endl; cout << "Author: " << books[i]
.author << endl; found = 1; break; } } if (found == 0) { cout << "Book not found.\n"; } } void displayBooks() { if (totalBooks == 0) { cout << "No books to display.\n";
return; } string table[MAX][3]; for (int i = 0; i < totalBooks; i++) { table[i][0] = intToStr(books[i].id); table[i][1] = books[i].title; table[i][2] = books[i].author;
} cout << "ID\tTitle\t\tAuthor\n"; for (int i = 0; i < totalBooks; i++) { cout << table[i][0] << "\t" << table[i][1] << "\t\t" << table[i][2] << endl; } }

int main() { books = new Book[capacity]; int choice; while (true) { cout << "\nLibrary Menu:\n"; cout << "1. Add Book\n2. Delete Book\n3. Undo Delete\n4. Search Book\n5.
Display All Books\n6. Exit\n"; cout << "Enter your choice: "; cin >> choice; if (choice == 1) addBook(); else if (choice == 2) deleteBook(); else if (choice == 3) undoDelete(); 
else if (choice == 4) searchBook(); else if (choice == 5) displayBooks(); else if (choice == 6) { cout << "Exiting program.\n"; break; } else { cout << "Invalid choice. 
Try again.\n"; } } delete[] books; return 0; }
