# 41443143

作業四

## 解題說明

這題要製作Matrix類別用來儲存矩陣非零項的row,col,data
使用operator+,operator-,operator*,實現矩陣相加,相減,相乘
以及transpose()翻轉矩陣

### 解題策略

1. 建立Triple結構用來儲存row,col與value
2. 建立MatrixNode與Matrix的架構
3. 規劃av回收串列,並在解構子中回收節點
4. 實作copy constructor與operator=賦值運算子
5. 為了能有效率的debug，先實作輸入與輸出的運算子多載:operator>>&<<
6. 實作矩陣運算功能: 矩陣相加operator+，矩陣相減operator-，矩陣相乘operator*，矩陣翻轉Transpose()
7. 完成主程式的輸入矩陣，計算後輸出答案。

## 程式實作

以下為主要程式碼：

```cpp
#include <iostream>
#include <algorithm>

using namespace std;

struct Triple { int row, col, value; };
class Matrix;

class MatrixNode {
    friend class Matrix;
    friend istream& operator>>(istream&, Matrix&);
    friend ostream& operator<<(ostream&, const Matrix&);
public:
    MatrixNode(bool b, Triple* t) {
        head = b;
        if (b) { right = down = next = this; }
        else {
            right = down = nullptr;
            next = nullptr;
            triple = *t;
        }
    }
private:
    MatrixNode* down, * right;
    bool head;
    union {
        MatrixNode* next;
        Triple triple;
    };

};

class Matrix {
    friend istream& operator>>(istream&, Matrix&);
    friend ostream& operator<<(ostream&, const Matrix&);
public:
    //Matrix(const Matrix& a);
    Matrix() :headnode(nullptr) {}
    ~Matrix() {
        if (!headnode)return;
        MatrixNode* x = headnode->right;
        headnode->right = av;
        av = headnode;

        while (x != headnode) {
            MatrixNode* y = x->right;
            while (y != x) {
                MatrixNode* nxt = y->right;
                y->right = av;
                av = y;
                y = nxt;
            }
            MatrixNode* nextHead = x->next;
            x->right = av;
            av = x;
            x = nextHead;
        }
        headnode = 0;
    }

    Matrix(const Matrix& a) : headnode(nullptr) {
        if (!a.headnode) return;

        Triple s = a.headnode->triple;
        headnode = new MatrixNode(false, &s);
        int p = max(s.row, s.col);
        if (p == 0 || a.headnode->right == a.headnode) {
            headnode->right = headnode;
            return;
        }

        MatrixNode** head = new MatrixNode * [p];
        MatrixNode** colLast = new MatrixNode * [p];
        for (int i = 0; i < p; i++) {
            head[i] = new MatrixNode(true, nullptr);
            head[i]->next = head[i];
            colLast[i] = head[i];
        }

        MatrixNode* srcHead = a.headnode->right;
        for (int i = 0; i < p; i++) {
            MatrixNode* rowLast = head[i];
            for (MatrixNode* cur = srcHead->right; cur != srcHead; cur = cur->right) {
                Triple t = cur->triple;
                MatrixNode* node = new MatrixNode(false, &t);
                rowLast = rowLast->right = node;
                colLast[t.col] = colLast[t.col]->down = node;
            }
            rowLast->right = head[i];
            srcHead = srcHead->next;
        }

        for (int i = 0; i < s.col; i++) {
            colLast[i]->down = head[i];
        }
        for (int i = 0; i < p - 1; i++) {
            head[i]->next = head[i + 1];
        }
        head[p - 1]->next = headnode;
        headnode->right = head[0];

        delete[] colLast;
        delete[] head;
    }

    Matrix& operator=(const Matrix& a) {
        if (this == &a) return *this;

        if (headnode) {
            MatrixNode* x = headnode->right;
            headnode->right = av;
            av = headnode;

            while (x != headnode) {
                MatrixNode* y = x->right;
                while (y != x) {
                    MatrixNode* nxt = y->right;
                    y->right = av;
                    av = y;
                    y = nxt;
                }
                MatrixNode* nextHead = x->next;
                x->right = av;
                av = x;
                x = nextHead;
            }
            headnode = nullptr;
        }

        if (!a.headnode) return *this;

        Triple s = a.headnode->triple;
        headnode = new MatrixNode(false, &s);
        int p = max(s.row, s.col);
        if (p == 0 || a.headnode->right == a.headnode) {
            headnode->right = headnode;
            return *this;
        }

        MatrixNode** head = new MatrixNode * [p];
        MatrixNode** colLast = new MatrixNode * [p];
        for (int i = 0; i < p; i++) {
            head[i] = new MatrixNode(true, nullptr);
            head[i]->next = head[i];
            colLast[i] = head[i];
        }

        MatrixNode* srcHead = a.headnode->right;
        for (int i = 0; i < p; i++) {
            MatrixNode* rowLast = head[i];
            for (MatrixNode* cur = srcHead->right; cur != srcHead; cur = cur->right) {
                Triple t = cur->triple;
                MatrixNode* node = new MatrixNode(false, &t);
                rowLast = rowLast->right = node;
                colLast[t.col] = colLast[t.col]->down = node;
            }
            rowLast->right = head[i];
            srcHead = srcHead->next;
        }

        for (int i = 0; i < s.col; i++) {
            colLast[i]->down = head[i];
        }
        for (int i = 0; i < p - 1; i++) {
            head[i]->next = head[i + 1];
        }
        head[p - 1]->next = headnode;
        headnode->right = head[0];

        delete[] colLast;
        delete[] head;
        return *this;
    }

    Matrix Transpose() const {
        Matrix res;
        if (!headnode) return res;

        Triple s = headnode->triple;
        Triple ts{ s.col, s.row, s.value };
        res.headnode = new MatrixNode(false, &ts);

        int p = max(ts.row, ts.col);
        if (p == 0 || headnode->right == headnode) {
            res.headnode->right = res.headnode;
            return res;
        }

        MatrixNode** head = new MatrixNode * [p];
        MatrixNode** colLast = new MatrixNode * [p];
        for (int i = 0; i < p; i++) {
            head[i] = new MatrixNode(true, nullptr);
            head[i]->next = head[i];
            colLast[i] = head[i];
        }

        MatrixNode* srcHead = headnode->right;
        for (int i = 0; i < p; i++) {
            MatrixNode* rowLast = head[i];
            for (MatrixNode* cur = srcHead->right; cur != srcHead; cur = cur->right) {
                Triple t{ cur->triple.col, cur->triple.row, cur->triple.value };
                MatrixNode* node = new MatrixNode(false, &t);
                rowLast = rowLast->right = node;
                colLast[t.col] = colLast[t.col]->down = node;
            }
            rowLast->right = head[i];
            srcHead = srcHead->next;
        }

        for (int i = 0; i < ts.col; i++) colLast[i]->down = head[i];
        for (int i = 0; i < p - 1; i++) head[i]->next = head[i + 1];
        head[p - 1]->next = res.headnode;
        res.headnode->right = head[0];

        delete[] colLast;
        delete[] head;
        return res;
    }

    Matrix operator+(const Matrix& b) const {
        Matrix res;
        if (!headnode || !b.headnode) return res;

        Triple sa = headnode->triple;
        Triple sb = b.headnode->triple;
        if (sa.row != sb.row || sa.col != sb.col) {
            cerr << "Matrix dimension mismatch in operator+\n";
            return res;
        }

        int rows = sa.row, cols = sa.col;
        int p = max(rows, cols);
        Triple sr{ rows, cols, 0 };
        res.headnode = new MatrixNode(false, &sr);

        if (p == 0) {
            res.headnode->right = res.headnode;
            return res;
        }

        MatrixNode** head = new MatrixNode * [p];
        MatrixNode** colLast = new MatrixNode * [p];
        for (int i = 0; i < p; i++) {
            head[i] = new MatrixNode(true, nullptr);
            head[i]->next = head[i];
            colLast[i] = head[i];
        }

        MatrixNode* ha = headnode->right;
        MatrixNode* hb = b.headnode->right;
        int nnz = 0;

        for (int r = 0; r < p; r++) {
            MatrixNode* pa = ha->right;
            MatrixNode* pb = hb->right;
            MatrixNode* rowLast = head[r];

            while (pa != ha && pb != hb) {
                if (pa->triple.col < pb->triple.col) {
                    Triple t = pa->triple;
                    MatrixNode* node = new MatrixNode(false, &t);
                    rowLast = rowLast->right = node;
                    colLast[t.col] = colLast[t.col]->down = node;
                    nnz++;
                    pa = pa->right;
                }
                else if (pb->triple.col < pa->triple.col) {
                    Triple t = pb->triple;
                    MatrixNode* node = new MatrixNode(false, &t);
                    rowLast = rowLast->right = node;
                    colLast[t.col] = colLast[t.col]->down = node;
                    nnz++;
                    pb = pb->right;
                }
                else {
                    int sum = pa->triple.value + pb->triple.value;
                    if (sum != 0) {
                        Triple t{ r, pa->triple.col, sum };
                        MatrixNode* node = new MatrixNode(false, &t);
                        rowLast = rowLast->right = node;
                        colLast[t.col] = colLast[t.col]->down = node;
                        nnz++;
                    }
                    pa = pa->right;
                    pb = pb->right;
                }
            }

            while (pa != ha) {
                Triple t = pa->triple;
                MatrixNode* node = new MatrixNode(false, &t);
                rowLast = rowLast->right = node;
                colLast[t.col] = colLast[t.col]->down = node;
                nnz++;
                pa = pa->right;
            }

            while (pb != hb) {
                Triple t = pb->triple;
                MatrixNode* node = new MatrixNode(false, &t);
                rowLast = rowLast->right = node;
                colLast[t.col] = colLast[t.col]->down = node;
                nnz++;
                pb = pb->right;
            }

            rowLast->right = head[r];
            ha = ha->next;
            hb = hb->next;
        }

        res.headnode->triple.value = nnz;

        for (int c = 0; c < cols; c++) colLast[c]->down = head[c];
        for (int i = 0; i < p - 1; i++) head[i]->next = head[i + 1];
        head[p - 1]->next = res.headnode;
        res.headnode->right = head[0];

        delete[] colLast;
        delete[] head;
        return res;
    }

    Matrix operator-(const Matrix& b) const {
        Matrix res;
        if (!headnode || !b.headnode) return res;

        Triple sa = headnode->triple;
        Triple sb = b.headnode->triple;
        if (sa.row != sb.row || sa.col != sb.col) {
            cerr << "Matrix dimension mismatch in operator-\n";
            return res;
        }

        int rows = sa.row, cols = sa.col;
        int p = max(rows, cols);
        Triple sr{ rows, cols, 0 };
        res.headnode = new MatrixNode(false, &sr);

        if (p == 0) {
            res.headnode->right = res.headnode;
            return res;
        }

        MatrixNode** head = new MatrixNode * [p];
        MatrixNode** colLast = new MatrixNode * [p];
        for (int i = 0; i < p; i++) {
            head[i] = new MatrixNode(true, nullptr);
            head[i]->next = head[i];
            colLast[i] = head[i];
        }

        MatrixNode* ha = headnode->right;
        MatrixNode* hb = b.headnode->right;
        int nnz = 0;

        for (int r = 0; r < p; r++) {
            MatrixNode* pa = ha->right;
            MatrixNode* pb = hb->right;
            MatrixNode* rowLast = head[r];

            while (pa != ha && pb != hb) {
                if (pa->triple.col < pb->triple.col) {
                    Triple t = pa->triple;
                    MatrixNode* node = new MatrixNode(false, &t);
                    rowLast = rowLast->right = node;
                    colLast[t.col] = colLast[t.col]->down = node;
                    nnz++;
                    pa = pa->right;
                }
                else if (pb->triple.col < pa->triple.col) {
                    Triple t{ r, pb->triple.col, -pb->triple.value };
                    MatrixNode* node = new MatrixNode(false, &t);
                    rowLast = rowLast->right = node;
                    colLast[t.col] = colLast[t.col]->down = node;
                    nnz++;
                    pb = pb->right;
                }
                else {
                    int diff = pa->triple.value - pb->triple.value;
                    if (diff != 0) {
                        Triple t{ r, pa->triple.col, diff };
                        MatrixNode* node = new MatrixNode(false, &t);
                        rowLast = rowLast->right = node;
                        colLast[t.col] = colLast[t.col]->down = node;
                        nnz++;
                    }
                    pa = pa->right;
                    pb = pb->right;
                }
            }

            while (pa != ha) {
                Triple t = pa->triple;
                MatrixNode* node = new MatrixNode(false, &t);
                rowLast = rowLast->right = node;
                colLast[t.col] = colLast[t.col]->down = node;
                nnz++;
                pa = pa->right;
            }

            while (pb != hb) {
                Triple t{ r, pb->triple.col, -pb->triple.value };
                MatrixNode* node = new MatrixNode(false, &t);
                rowLast = rowLast->right = node;
                colLast[t.col] = colLast[t.col]->down = node;
                nnz++;
                pb = pb->right;
            }

            rowLast->right = head[r];
            ha = ha->next;
            hb = hb->next;
        }

        res.headnode->triple.value = nnz;

        for (int c = 0; c < cols; c++) colLast[c]->down = head[c];
        for (int i = 0; i < p - 1; i++) head[i]->next = head[i + 1];
        head[p - 1]->next = res.headnode;
        res.headnode->right = head[0];

        delete[] colLast;
        delete[] head;
        return res;
    }

    Matrix operator*(const Matrix& b) const {
        Matrix res;
        if (!headnode || !b.headnode) return res;

        Triple sa = headnode->triple;
        Triple sb = b.headnode->triple;
        if (sa.col != sb.row) {
            cerr << "Matrix dimension mismatch in operator*\n";
            return res;
        }

        int rows = sa.row, cols = sb.col;
        int p = max(rows, cols);
        Triple sr{ rows, cols, 0 };
        res.headnode = new MatrixNode(false, &sr);

        if (p == 0 || headnode->right == headnode || b.headnode->right == b.headnode) {
            res.headnode->right = res.headnode;
            return res;
        }

        // 收集 B 各欄的表頭指標（B 的表頭環長度為 pbMax = max(sb.row, sb.col)）
        int pbMax = max(sb.row, sb.col);
        MatrixNode** bColHead = new MatrixNode * [pbMax];
        MatrixNode* bh = b.headnode->right;
        for (int j = 0; j < pbMax; j++) {
            bColHead[j] = bh;
            bh = bh->next;
        }

        MatrixNode** head = new MatrixNode * [p];
        MatrixNode** colLast = new MatrixNode * [p];
        for (int i = 0; i < p; i++) {
            head[i] = new MatrixNode(true, nullptr);
            head[i]->next = head[i];
            colLast[i] = head[i];
        }

        MatrixNode* ah = headnode->right;
        int nnz = 0;

        for (int i = 0; i < rows; i++) {
            MatrixNode* rowLast = head[i];
            if (ah->right != ah) {
                for (int j = 0; j < cols; j++) {
                    int sum = 0;
                    MatrixNode* pa = ah->right;
                    MatrixNode* pb = bColHead[j]->down;

                    while (pa != ah && pb != bColHead[j]) {
                        if (pa->triple.col < pb->triple.row) {
                            pa = pa->right;
                        }
                        else if (pa->triple.col > pb->triple.row) {
                            pb = pb->down;
                        }
                        else {
                            sum += pa->triple.value * pb->triple.value;
                            pa = pa->right;
                            pb = pb->down;
                        }
                    }

                    if (sum != 0) {
                        Triple t{ i, j, sum };
                        MatrixNode* node = new MatrixNode(false, &t);
                        rowLast = rowLast->right = node;
                        colLast[j] = colLast[j]->down = node;
                        nnz++;
                    }
                }
            }
            rowLast->right = head[i];
            ah = ah->next;
        }

        // 補齊 rows 之後的空列表頭（若 cols > rows）
        for (int i = rows; i < p; i++) {
            head[i]->right = head[i];
        }

        res.headnode->triple.value = nnz;

        for (int c = 0; c < cols; c++) colLast[c]->down = head[c];
        for (int i = 0; i < p - 1; i++) head[i]->next = head[i + 1];
        head[p - 1]->next = res.headnode;
        res.headnode->right = head[0];

        delete[] colLast;
        delete[] head;
        delete[] bColHead;
        return res;
    }

private:
    MatrixNode* headnode;
    static MatrixNode* av;
};

MatrixNode* Matrix::av = nullptr;

istream& operator>>(istream& is, Matrix& matrix) {
    Triple s;
    is >> s.row >> s.col >> s.value;
    int p = max(s.row, s.col);
    matrix.headnode = new MatrixNode(false, &s);
    if (p == 0) { matrix.headnode->right = matrix.headnode; return is; }
    MatrixNode** head = new MatrixNode * [p];
    for (int i = 0; i < p; i++) {
        head[i] = new MatrixNode(true, 0);
        head[i]->next = head[i];
    }
    int currentRow = 0;
    MatrixNode* last = head[0];

    for (int i = 0; i < s.value; i++) {
        Triple t;
        is >> t.row >> t.col >> t.value;
        if (t.row > currentRow) {
            last->right = head[currentRow];
            currentRow = t.row;
            last = head[currentRow];
        }
        last = last->right = new MatrixNode(false, &t);
        head[t.col]->next = head[t.col]->next->down = last;
    }
    last->right = head[currentRow];
    for (int i = 0; i < s.col; i++)head[i]->next->down = head[i];
    for (int i = 0; i < p - 1; i++)head[i]->next = head[i + 1];
    head[p - 1]->next = matrix.headnode;
    matrix.headnode->right = head[0];
    delete[]head;
    return is;
}

ostream& operator<<(ostream& os, const Matrix& matrix) {
    if (!matrix.headnode) return os;

    const Triple& s = matrix.headnode->triple;
    os << s.row << " " << s.col << " " << s.value << "\n";

    int p = max(s.row, s.col);
    if (p == 0 || matrix.headnode->right == matrix.headnode) return os;

    MatrixNode* h = matrix.headnode->right;
    for (int i = 0; i < p; i++) {
        for (MatrixNode* cur = h->right; cur != h; cur = cur->right) {
            os << cur->triple.row << " "
                << cur->triple.col << " "
                << cur->triple.value << "\n";
        }
        h = h->next;
    }
    return os;
}

void showlist() {
    cout << "==========list==========" << endl;
    cout << "1.相加" << endl;
    cout << "2.相減" << endl;
    cout << "3.相乘" << endl;
    cout << "4.翻轉" << endl;
    cout << "5.顯示" << endl;
    cout << "0.結束" << endl;
}

int main()
{
    Matrix a, b;
    cout << "輸入A矩陣:" << endl;
    cin >> a;
    cout << "輸入B矩陣:" << endl;
    cin >> b;

    cout << "=== A ===\n" << a;
    cout << "=== B ===\n" << b;

    showlist();
    int c;
    while (cin >> c && c != 0) {
        switch (c) {
        case 1: {
            cout << a + b;
            break;
        }
        case 2: {
            cout << a - b;
            break;
        }
        case 3: {
            cout << a * b;
            break;
        }
        case 4: {
            cout << "請輸入要翻轉的矩陣(1.A, 2.B):";
            int n;
            cin >> n;
            if (n == 1)cout << a.Transpose();
            else if (n == 2) cout << b.Transpose();
            break;
        }
        case 5: {
            cout << "===== A ===== " << endl;
            cout << a;
            cout << "===== B ===== " << endl;
            cout << b;
            break;
        }
        }
        showlist();
    }
}
```

## 效能分析

1. 時間複雜度：
     設矩陣為m*n，p=max(m,n)，非零項數分別為 $t_A$ , $t_B$ 或 $t$
   
     |項目|時間複雜度|
     |----|---------|
     |operator>>|$O(p+t)$|
     |operator<<|$O(p+t)$|
     |Matrix(拷貝建構子)|$O(p+t)$|
     |~Matrix(解構子)|$O(p+t)$|
     |operator=|$O(p + t_{\text{old}} + t_{\text{new}})$|
     |operator+/operator-|$O(p + t_A + t_B)$|
     |operator*|$O\left(m \cdot n \cdot \left(\frac{t_A}{m} + \frac{t_B}{n}\right) + p + t_{\text{out}}\right)$|
     |transpose()|$O(p+t)$|
2. 空間複雜度：
     設矩陣為m*n，p=max(m,n)，非零項數分別為 $t_A$ , $t_B$ 或 $t$ ,av回收串列設其暫存節點數為 $t_{\text{av}}$
   
     |項目|空間複雜度|
     |----|---------|
     |矩陣本身|$O(p+t)$|
     |operator>>|$O(p+t)$|
     |operator<<|$O(1)$|
     |Matrix(拷貝建構子)|$O(p+t)$|
     |~Matrix(解構子)|$O(1)$|
     |operator=|$O(p + t_{\text{new}})$|
     |operator+/operator-|$O(p + t_{\text{out}})$|
     |operator*|$O(p + p_B + t_{\text{out}})$|
     |transpose()|$O(p+t)$|
     |回收池|$O(t_{\text{av}})$|
## 測試與驗證

### 測試案例

| 測試案例 | 矩陣 A | 矩陣 B | 運算方式 | 預期輸出 | 實際輸出 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 測試一 | `3 3 3`<br>`0 0 5`<br>`1 2 3`<br>`2 1 -4` | `3 3 3`<br>`0 0 -5`<br>`1 2 2`<br>`2 2 6` | 相加 | `3 3 3`<br>`1 2 5`<br>`2 1 -4`<br>`2 2 6` | `3 3 3`<br>`1 2 5`<br>`2 1 -4`<br>`2 2 6` |
| | 同上 | 同上 | 相減 | `3 3 4`<br>`0 0 10`<br>`1 2 1`<br>`2 1 -4`<br>`2 2 -6` | `3 3 4`<br>`0 0 10`<br>`1 2 1`<br>`2 1 -4`<br>`2 2 -6` |
| | 同上 | 同上 | 相乘 | `3 3 3`<br>`0 0 -25`<br>`1 2 18`<br>`2 2 -8` | `3 3 3`<br>`0 0 -25`<br>`1 2 18`<br>`2 2 -8` |
| | 同上 | `/` | 翻轉(A) | `3 3 3`<br>`0 0 5`<br>`2 1 3`<br>`1 2 -4` | `3 3 3`<br>`0 0 5`<br>`2 1 3`<br>`1 2 -4` |
| 測試二 | `2 3 2`<br>`0 2 4`<br>`1 0 2` | `3 4 2`<br>`0 1 3`<br>`2 3 5` | 相加 | `Matrix dimension mismatch in operator+` | `Matrix dimension mismatch in operator+` |
| | 同上 | 同上 | 相減 | `Matrix dimension mismatch in operator-` | `Matrix dimension mismatch in operator-` |
| | 同上 | 同上 | 相乘 | `2 4 2`<br>`0 3 20`<br>`1 1 6` | `2 4 2`<br>`0 3 20`<br>`1 1 6` |
| | 同上 | `/` | 翻轉(A) | `3 2 2`<br>`2 0 4`<br>`0 1 2` | `3 2 2`<br>`2 0 4`<br>`0 1 2` |
| 測試三 | `2 2 0` | `2 2 0` | 相加 | `2 2 0` | `2 2 0` |
| | 同上 | 同上 | 相減 | `2 2 0` | `2 2 0` |
| | 同上 | 同上 | 相乘 | `2 2 0` | `2 2 0` |
| | 同上 | `/` | 翻轉(A) | `2 2 0` | `2 2 0` |

## 申論及開發報告
    這次使用鏈結串列(link list) 儲存多項式，最大的優勢是可以使用剛好的儲存空間，而不會像傳統陣列受限於固定長度或浪費空間。
### 問題與解決方法
    未合併次方數相同的項:進行多項式相乘時可能產生複數個次方數相同的項，會造成輸出兩個相同次方的項(例：$(x^2+2)*(x^2+1)$=$x^4+x^2+2x^2+2$)。
        解決方法:在InsertTerm()中使用迴圈從高次方項開始檢查，若有同次方項則將係數相加。
    

