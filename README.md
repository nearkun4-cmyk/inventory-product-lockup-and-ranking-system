# inventory-product-lockup-and-ranking-system
#include <algorithm>
#include <iostream>
#include <queue>
#include <string>
#include <vector>

struct Item {
    int id;
    std::string name;
    double price;
    int unitsSold;
};

// ---------------- BST Node for Lookup by Item ID ----------------
struct BstNode {
    Item data;
    BstNode* left = nullptr;
    BstNode* right = nullptr;

    explicit BstNode(const Item& item) : data(item) {}
};

BstNode* insertBst(BstNode* root, const Item& item) {
    if (!root) {
        return new BstNode(item);
    }
    if (item.id < root->data.id) {
        root->left = insertBst(root->left, item);
    } else if (item.id > root->data.id) {
        root->right = insertBst(root->right, item);
    } else {
        // Update existing item if ID matches
        root->data = item;
    }
    return root;
}

const Item* findById(BstNode* root, int targetId) {
    BstNode* curr = root;
    while (curr) {
        if (targetId == curr->data.id) {
            return &curr->data;
        }
        curr = (targetId < curr->data.id) ? curr->left : curr->right;
    }
    return nullptr;
}

void freeBst(BstNode* root) {
    if (!root) return;
    freeBst(root->left);
    freeBst(root->right);
    delete root;
}

// ---------------- Heap Comparator for Ranking by Sales ----------------
struct CompareBySales {
    // Returns true if 'a' should come AFTER 'b' in a max-heap
    bool operator()(const Item& a, const Item& b) const {
        return a.unitsSold < b.unitsSold;
    }
};

// ---------------- Binary Search on Price-Sorted List ----------------
// Finds the first item with price >= targetPrice
int lowerBoundPrice(const std::vector<Item>& sortedByPrice, double targetPrice) {
    int low = 0;
    int high = static_cast<int>(sortedByPrice.size());

    while (low < high) {
        int mid = low + (high - low) / 2;
        if (sortedByPrice[mid].price < targetPrice) {
            low = mid + 1;
        } else {
            high = mid;
        }
    }
    return low;
}
