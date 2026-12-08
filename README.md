import json
from pathlib import Path

FILE = Path("documents.json")


def load_documents():
    if FILE.exists():
        try:
            data = json.loads(FILE.read_text(encoding="utf-8"))
            return data if isinstance(data, list) else []
        except (json.JSONDecodeError, OSError):
            print("Error loading documents.")
    return []


def save_documents(documents):
    FILE.write_text(
        json.dumps(documents, indent=4),
        encoding="utf-8"
    )


def add_document(documents):
    name = input("Document name: ").strip()
    category = input("Category: ").strip()

    if not name or not category:
        print("Name and category are required.")
        return

    if any(doc["name"].lower() == name.lower() for doc in documents):
        print("This document already exists.")
        return

    try:
        size = float(input("File size in MB: "))

        if size < 0:
            raise ValueError
    except ValueError:
        print("Invalid file size.")
        return

    documents.append({
        "name": name,
        "category": category,
        "size_mb": size
    })

    save_documents(documents)
    print("Document added successfully.")


def show_documents(documents):
    if not documents:
        print("No documents found.")
        return

    print("\n--- Document Collection ---")

    for index, doc in enumerate(documents, 1):
        print(
            f"{index}. {doc['name']} | "
            f"Category: {doc['category']} | "
            f"Size: {doc['size_mb']:.2f} MB"
        )


def search_documents(documents):
    keyword = input("Search keyword: ").strip().lower()

    if not keyword:
        print("Search keyword cannot be empty.")
        return

    results = [
        doc for doc in documents
        if keyword in doc["name"].lower()
        or keyword in doc["category"].lower()
    ]

    print("\n--- Search Results ---")

    if not results:
        print("No matching documents found.")
        return

    for doc in results:
        print(
            f"{doc['name']} | {doc['category']} | "
            f"{doc['size_mb']:.2f} MB"
        )


def show_categories(documents):
    categories = {}

    for doc in documents:
        category = doc["category"]
        categories[category] = categories.get(category, 0) + 1

    print("\n--- Document Categories ---")

    if not categories:
        print("No categories available.")
        return

    for category, count in sorted(categories.items()):
        print(f"{category}: {count} documents")


def show_statistics(documents):
    if not documents:
        print("No documents available.")
        return

    total_size = sum(doc["size_mb"] for doc in documents)
    largest = max(documents, key=lambda doc: doc["size_mb"])

    print("\n--- Storage Statistics ---")
    print(f"Total documents: {len(documents)}")
    print(f"Total storage: {total_size:.2f} MB")
    print(f"Average file size: {total_size / len(documents):.2f} MB")
    print(f"Largest document: {largest['name']}")
    print(f"Largest file size: {largest['size_mb']:.2f} MB")


def delete_document(documents):
    show_documents(documents)

    if not documents:
        return

    try:
        index = int(input("Document number to delete: ")) - 1

        if not 0 <= index < len(documents):
            raise IndexError
    except (ValueError, IndexError):
        print("Invalid selection.")
        return

    removed = documents.pop(index)
    save_documents(documents)

    print(f"Deleted: {removed['name']}")


def main():
    documents = load_documents()

    while True:
        print("\n1. Add document")
        print("2. View documents")
        print("3. Search documents")
        print("4. View categories")
        print("5. Storage statistics")
        print("6. Delete document")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_document(documents)
        elif choice == "2":
            show_documents(documents)
        elif choice == "3":
            search_documents(documents)
        elif choice == "4":
            show_categories(documents)
        elif choice == "5":
            show_statistics(documents)
        elif choice == "6":
            delete_document(documents)
        elif choice == "7":
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
