# 41443143

作業三

## 解題說明

這題要製作term類別用來儲存多項式非零項的係數與指數
term的資料結構則採用circular link list實作
以及polynomial類別計算多項式相加，相乘及帶入x的值

### 解題策略

1. 建立ChainNode、Chain與ChainIterator(Begin(),End())的架構
2. 建立term與polynomial的基本架構
3. 在term宣告coef與exp用來儲存係數與指數
4. 用InsertTerm函式將coef & exp 儲存進 Chain 並實作自動擴充儲存空間
5. 為了能有效率的debug，先實作輸入與輸出的運算子多載:重載>>&<<
6. 實作計算功能: 多項式相加operator+，多項式相減operator-，多項式相乘operator*，多項式求值evaluate
7. 完成主程式的輸入多項式，計算後輸出答案。

## 程式實作

以下為主要程式碼：

```cpp
#include <iostream>

using namespace std;

struct term;
template <class T> class polynomial;
template <class T> class Chain;
template <class T> class ChainIterator;

/*ostream& operator<<(ostream& os, const polynomial& p);
istream& operator>>(istream& is, polynomial& p);*/
ostream& operator<<(ostream& os, const term& t);

struct term{
    /*friend polynomial<T>;
    friend ostream& operator<<(ostream& os, const polynomial& p);
    friend istream& operator>>(istream& is, polynomial& p);
    friend ostream& operator<<(ostream& os, const term& t);*/

    int coef;
    int exp;

    term(int c = 0, int e = 0) :coef(c), exp(e) {}
    bool operator==(const term& other) const {
        return coef == other.coef && exp == other.exp;
    }
};

template <class T>
class ChainNode {

    template <class U> friend class polynomial;

    friend class Chain<T>;
    friend class ChainIterator<T>;
    friend class polynomial<T>;
    //friend ChainNode<T>* GetNode<T>();
    //friend void RetNode<T>(ChainNode<T>* node);
    friend ostream& operator<<(ostream& os, const polynomial<T>& x);
    friend istream& operator>>(istream& is, polynomial<T>& x);
private:
    T data;
    ChainNode<T>* link;
public:
    ChainNode() { link = 0; }
    ChainNode(const T& data) { link = 0; this->data = data; }
    ChainNode(const T& data, ChainNode<T>* link) { this->data = data; this->link = link; }
};

template <class T>
class ChainIterator {
    friend class Chain<T>;
    friend class polynomial<T>;
private:
    ChainNode<T>* current;
public:
    ChainIterator(ChainNode<T>* node = 0) { current = node; }

    T& operator*() const { return current->data; }
    T* operator->() const { return &(current->data); }

    ChainIterator<T>& operator++() {
        current = current->link;
        return *this;
    }

    bool operator==(const ChainIterator<T>& right) const {
        return current == right.current;
    }

    bool operator!=(const ChainIterator<T>& right) const {
        return current != right.current;
    }

};

template<class T>
class Chain {

    template <class U> friend class polynomial;

    friend class polynomial<T>;
    friend ostream& operator<<(ostream& os, const polynomial<T>& x);
    friend istream& operator>>(istream& is, polynomial<T>& x);
public:
    typedef ChainIterator<T> iterator;
private:
    ChainNode<T>* header = new ChainNode<T>;
public:
    Chain() { header->link = header; }

    iterator Begin() const { return iterator(header->link); }
    iterator End() const { return iterator(header); }

    int IndexOf(const T& p) const {
        ChainNode<T>* c = header->link;
        int index = 0;

        while (c != header) {
            if (c->data == p)return index;
            c = c->link;
            index++;
        }
        return -1;
    }

    void Delete(int index) {
        ChainNode<T>* d;

        if (index == 0) {
            d = header->link;
            header->link = d->link;
        }
        else {
            ChainNode<T>* p = header->link;
            for (int i = 0; i < index - 1; i++) {
                p = p->link;
            }
            d = p->link;
            p->link = p->link->link;
        }
        delete d;
    }

    void Insert(int index, const T& data) {
        ChainNode<T>* i = new ChainNode<T>;

        if (index == 0) {
            i->link = header->link;
            header->link = i;
        }
        else {
            ChainNode<T>* p = header->link;
            for (int j = 0; j < index - 1; j++) {
                p = p->link;
            }

            i->link = p->link;
            p->link = i;
        }
        i->data = data;
    }

    void Display() {
        ChainNode<T>* p = header->link;
        while (p != header)
        {
            cout << p->data << " -> ";
            p = p->link;
        }
        //cout << "NULL" << endl;
    }

};

ChainNode<term>* av = 0;

/*ChainNode<term>* GetNode() {
    if (av != 0) {
        ChainNode<term>* node = av;
        av = av->link;
        node->link = 0;
        return node;
    }
    return new ChainNode<term>;
}

void RetNode(ChainNode<term>* node) {
    if (node == 0) return;
    node->link = av;
    av = node;
}*/

template <class T>
class polynomial {
    //friend istream& operator>>(istream& is, polynomial<T>& x);
    //friend ostream& operator<<(ostream& os, const polynomial<T>& x);

    friend istream& operator>>(istream& is, polynomial<T>& x) {
        int n;
        is >> n;
        for (int i = 0; i < n; i++) {
            int c, e;
            is >> c >> e;
            x.AppendTerm(c, e);
        }
        return is;
    }

    friend ostream& operator<<(ostream& os, const polynomial<T>& x) {
        os << x.TermCount();
        for (Chain<term>::iterator it = x.poly.Begin(); it != x.poly.End(); ++it) {
            os << " " << it->coef << " " << it->exp;
        }
        return os;
    }

private:
    Chain<term> poly;
    static ChainNode<term>* av;

    static ChainNode<term>* GetNode() {
        if (av != 0) {
            ChainNode<term>* node = av;
            av = av->link;
            node->link = 0;
            return node;
        }
        return new ChainNode<term>;
    }

    static void RetNode(ChainNode<term>* node) {
        if (node == 0) return;
        node->link = av;
        av = node;
    }

public:
    polynomial() {}

    ~polynomial() {
        if (poly.header->link != poly.header) {
            ChainNode<term>* last = poly.header->link;
            while (last->link != poly.header) {
                last = last->link;
            }
            last->link = av;
            av = poly.header->link;
            poly.header->link = poly.header;
        }
    }

    polynomial(const polynomial& a) {
        for (ChainNode<term>* p = a.poly.header->link; p != a.poly.header; p = p->link) {
            AppendTerm(p->data.coef, p->data.exp);
        }
    }

    const polynomial& operator=(const polynomial& a) {
        if (this == &a) return *this;
        if (poly.header->link != poly.header) {
            ChainNode<term>* last = poly.header->link;
            while (last->link != poly.header) {
                last = last->link;
            }
            last->link = av;
            av = poly.header->link;
            poly.header->link = poly.header;
        }
        for (ChainNode<term>* p = a.poly.header->link; p != a.poly.header; p = p->link) {
            AppendTerm(p->data.coef, p->data.exp);
        }
        return *this;
    }

    int TermCount() const {
        int count = 0;
        for (ChainNode<term>* p = poly.header->link; p != poly.header; p = p->link) {
            count++;
        }
        return count;
    }

    void AppendTerm(int coef, int exp) {
        if (coef == 0) return;
        ChainNode<term>* last = poly.header;
        while (last->link != poly.header) {
            last = last->link;
        }
        ChainNode<term>* node = GetNode();
        node->data = term(coef, exp);
        node->link = poly.header;
        last->link = node;
    }

    polynomial operator+(const polynomial& b) const {
        polynomial<T> res;
        ChainNode<term>* pa = poly.header->link;
        ChainNode<term>* pb = b.poly.header->link;

        while (pa != poly.header && pb != b.poly.header) {
            if (pa->data.exp == pb->data.exp) {
                int sum = pa->data.coef + pb->data.coef;
                if (sum != 0) res.AppendTerm(sum, pa->data.exp);
                pa = pa->link;
                pb = pb->link;
            }
            else if (pa->data.exp > pb->data.exp) {
                res.AppendTerm(pa->data.coef, pa->data.exp);
                pa = pa->link;
            }
            else {
                res.AppendTerm(pb->data.coef, pb->data.exp);
                pb = pb->link;
            }
        }

        while (pa != poly.header) {
            res.AppendTerm(pa->data.coef, pa->data.exp);
            pa = pa->link;
        }
        while (pb != b.poly.header) {
            res.AppendTerm(pb->data.coef, pb->data.exp);
            pb = pb->link;
        }
        return res;
    }

    polynomial operator-(const polynomial& b) const {
        polynomial<T> res;
        ChainNode<term>* pa = poly.header->link;
        ChainNode<term>* pb = b.poly.header->link;

        while (pa != poly.header && pb != b.poly.header) {
            if (pa->data.exp == pb->data.exp) {
                int diff = pa->data.coef - pb->data.coef;
                if (diff != 0) res.AppendTerm(diff, pa->data.exp);
                pa = pa->link;
                pb = pb->link;
            }
            else if (pa->data.exp > pb->data.exp) {
                res.AppendTerm(pa->data.coef, pa->data.exp);
                pa = pa->link;
            }
            else {
                res.AppendTerm(-pb->data.coef, pb->data.exp);
                pb = pb->link;
            }
        }

        while (pa != poly.header) {
            res.AppendTerm(pa->data.coef, pa->data.exp);
            pa = pa->link;
        }
        while (pb != b.poly.header) {
            res.AppendTerm(-pb->data.coef, pb->data.exp);
            pb = pb->link;
        }
        return res;
    }

    void InsertTerm(int coef, int exp) {
        if (coef == 0) return;

        ChainNode<term>* prev = poly.header;
        ChainNode<term>* curr = poly.header->link;

        while (curr != poly.header && curr->data.exp > exp) {
            prev = curr;
            curr = curr->link;
        }

        if (curr != poly.header && curr->data.exp == exp) {
            curr->data.coef += coef;
            if (curr->data.coef == 0) {
                prev->link = curr->link;
                RetNode(curr);
            }
            return;
        }

        ChainNode<term>* node = GetNode();
        node->data = term(coef, exp);
        node->link = curr;
        prev->link = node;
    }

    polynomial operator*(const polynomial& b) const {
        polynomial<T> res;
        for (ChainNode<term>* pa = poly.header->link; pa != poly.header; pa = pa->link) {
            for (ChainNode<term>* pb = b.poly.header->link; pb != b.poly.header; pb = pb->link) {
                int c = pa->data.coef * pb->data.coef;
                int e = pa->data.exp + pb->data.exp;
                res.InsertTerm(c, e);
            }
        }
        return res;
    }

    float Evaluate(float x) const {
        float sum = 0.0f;
        for (ChainNode<term>* p = poly.header->link; p != poly.header; p = p->link) {
            float power = 1.0f;
            int exp = p->data.exp;
            if (exp > 0) {
                for (int i = 0; i < exp; i++) {
                    power *= x;
                }
            }
            else if (exp < 0) {
                for (int i = 0; i < -exp; i++) {
                    power /= x;
                }
            }
            sum += p->data.coef * power;
        }
        return sum;
    }

}; template <class T>
    ChainNode<term>* polynomial<T>::av = 0;

/*istream& operator>>(istream& is, polynomial& x) {
    int n;
    is >> n;
    for (int i = 0; i < n; i++) {
        int c, e;
        is >> c >> e;
        x.AppendTerm(c, e);
    }
    return is;
}

ostream& operator<<(ostream& os, const polynomial& x) {
    os << x.TermCount();
    for (ChainNode<term>* p = x.poly.header->link; p != x.poly.header; p = p->link) {
        os << " " << p->data.coef << " " << p->data.exp;
    }
    return os;
}*/

ostream& operator<<(ostream& os, const term& t) {
    os << "(" << t.coef << "X^ " << t.exp << ")";
    return os;
}

int main()
{

    Chain<int> x;
    x.Insert(0, 30);
    x.Insert(0, 20);
    x.Insert(0, 10);

    Chain<int>::iterator xHere = x.Begin();
    Chain<int>::iterator xEnd = x.End();

    cout << "Chain<int> 走訪：";
    for (; xHere != xEnd; ++xHere) {
        cout << *xHere << " ";
    }
    cout << endl;

    polynomial<int> p1, p2;
    // 輸入範例：2 3 2 5 0  代表 2 項：3x^2 + 5x^0
    cout << "請輸入 p1（格式：n c1 e1 c2 e2 ...）：" << endl;
    cin >> p1;
    cout << "請輸入 p2（格式：n c1 e1 c2 e2 ...）：" << endl;
    cin >> p2;

    cout << "p1 = " << p1 << endl;
    cout << "p2 = " << p2 << endl;
    cout << "p1 + p2 = " << (p1 + p2) << endl;
    cout << "p1 - p2 = " << (p1 - p2) << endl;
    cout << "p1 * p2 = " << (p1 * p2) << endl;
    cout << "p1.Evaluate(2.0f) = " << p1.Evaluate(2.0f) << endl;

    polynomial<int> p3(p1);
    cout << "複製建構 p3 = " << p3 << endl;

    p3 = p2;
    cout << "指派後 p3 = " << p3 << endl;

    return 0;
}
```

## 效能分析

1. 時間複雜度：
     設a多項是有m個非零項，b多項是有n個非零項，相乘後有k個非零項
     |項目|時間複雜度|
     |----|---------|
     |GetNode/RetNode|$O(1)$|
     |InserTerm|$O(m)$|
     |operator+/operator-|$O(m+n)$|
     |operator*|$O(m*n*k)$|
     |evaluate|$O(m)$|
2. 空間複雜度：
     設a多項是有m個非零項，b多項是有n個非零項，相乘後有k個非零項
     |項目|空間複雜度|
     |----|---------|
     |a多項式|$O(m)$|
     |operator+/operator-|$O(m+n)$|
     |operator*|$O(m*n)$|
     |evaluate|$O(1)$|

## 測試與驗證

### 測試案例

| 測試案例 | 輸入參數 多項式一， 多項式二 | 運算方式 | 預期輸出 | 實際輸出 |
|----------|-------------------------|----------|----------|----------|
| 測試一   | $3x^2+2x+1$， $x^2-2x+5$| 相加      | 2 4 2 6 0 | 2 4 2 6 0 |
|         | 同上， 同上              | 相減      | 3 2 2 4 1 -4 0 | 3 2 2 4 1 -4 0 |
|         | 同上， 同上              | 相乘      | 5 3 4 -4 3 12 2 8 1 5 0 | 5 3 4 -4 3 12 2 8 1 5 0 |
|         | 同上， /                 | 代入x=2   | 17      |17        |
| 測試二   | $2x^3-4$， $x^2+3x$     | 相加     | 4 2 3 1 2 3 1 -4 0 | 4 2 3 1 2 3 1 -4 0 |
|         | 同上， 同上              | 相減     | 4 2 3 -1 2 -3 1 -4 0 | 4 2 3 -1 2 -3 1 -4 0 |
|         | 同上， 同上              | 相乘     | 4 2 5 6 4 -4 2 -12 1 | 4 2 5 6 4 -4 2 -12 1 |
|         | 同上， /                 | 代入x=2   | 12      | 12       |
| 測試三   | $5x$， $-5x$            | 相加     | 0        | 0        |
|         | 同上， 同上              | 相減     | 1 10 1   | 1 10 1 |
|         | 同上， 同上              | 相乘     | 1 -25 2 | 1 -25 2 |
|         | 同上， /                 | 代入x=2  | 10       | 10       |

## 申論及開發報告

### 問題與解決方法
    開發過程中遇到的問題主要有兩個:
        1.未建立copy constructor:進行多項式運算時會將答案儲存近一個新的多項式類別中，但若未建立copy constructor在複製過程會出現錯誤，造成程式崩潰。
            解決方法:建立copy constructor。
        2.未合併次方數相同的項:進行多項式相乘時可能產生複數個次方數相同的項，會造成輸出兩個相同次方的項(例：$(x^2+2)*(x^2+1)$=$x^4+x^2+2x^2+2$)。
            解決方法:在newterm函式中使用for迴圈檢查是否已經儲存過次方數相同的項，若有則直接加上coef。
### 優化方向
    若多項式的係數與指數有1，在數學式中可以省略不寫，但在程式中仍會輸出(例：1x，x^1)，可以加入判斷，若係數或指數為1則省略不輸出。
            

