## Mục lục: 

- [Mục lục:](#mục-lục)
- [Bài học:](#bài-học)
  - [Ý thứ nhất: Cách chèn cơ bản trực tiếp vào trong phần soạn thảo](#ý-thứ-nhất-cách-chèn-cơ-bản-trực-tiếp-vào-trong-phần-soạn-thảo)
  - [Ý thứ hai: Chèn gián tiếp từ file bên ngoài vào](#ý-thứ-hai-chèn-gián-tiếp-từ-file-bên-ngoài-vào)
  - [Ý thứ ba: Theo kiểu ngôn ngữ lập trình đó](#ý-thứ-ba-theo-kiểu-ngôn-ngữ-lập-trình-đó)
  - [Ý thứ tư: Ghi chú (caption) đoạn mã đó](#ý-thứ-tư-ghi-chú-caption-đoạn-mã-đó)
    - [Ý thứ tư chấm một: Mặc định cơ bản](#ý-thứ-tư-chấm-một-mặc-định-cơ-bản)
    - [Ý thứ tư chấm hai: Dòng caption nằm bên dưới đoạn mã](#ý-thứ-tư-chấm-hai-dòng-caption-nằm-bên-dưới-đoạn-mã)
  - [Ý thứ năm: Đóng khung đoạn mã](#ý-thứ-năm-đóng-khung-đoạn-mã)
- [Câu hỏi:](#câu-hỏi)
- [Tài liệu tham khảo:](#tài-liệu-tham-khảo)

## Bài học: 

### Ý thứ nhất: Cách chèn cơ bản trực tiếp vào trong phần soạn thảo

Gói: 

```tex
\usepackage{listings}
```

Đặt vào trong môi trường `lstlisting`:

```tex
\begin{lstlisting}
. . . 
\end{lstlistings}
```

Ví dụ với đoạn mã python cơ bản sau: 

```tex
% This document is compiled using pdfLaTeX
% You can switch XeLaTeX/pdfLaTeX/LaTeX/LuaLaTeX in Settings

\documentclass{article}

\usepackage{listings}

\begin{document}

\begin{lstlisting}
import numpy as np
    
def incmatrix(genl1,genl2):
    m = len(genl1)
    n = len(genl2)
    M = None #to become the incidence matrix
    VT = np.zeros((n*m,1), int)  #dummy variable
    
    #compute the bitwise xor matrix
    M1 = bitxormatrix(genl1)
    M2 = np.triu(bitxormatrix(genl2),1) 

    for i in range(m-1):
        for j in range(i+1, m):
            [r,c] = np.where(M2 == M1[i,j])
            for k in range(len(r)):
                VT[(i)*n + r[k]] = 1;
                VT[(i)*n + c[k]] = 1;
                VT[(j)*n + r[k]] = 1;
                VT[(j)*n + c[k]] = 1;
                
                if M is None:
                    M = np.copy(VT)
                else:
                    M = np.concatenate((M, VT), 1)
                
                VT = np.zeros((n*m,1), int)
    
    return M
\end{lstlisting}

\end{document}
```

---

### Ý thứ hai: Chèn gián tiếp từ file bên ngoài vào  

Tạo một file chứa code bên ngoài với đuôi là **.m** ở đây là **python.m**

```python
import numpy as np
    
def incmatrix(genl1,genl2):
    m = len(genl1)
    n = len(genl2)
    M = None #to become the incidence matrix
    VT = np.zeros((n*m,1), int)  #dummy variable
    
    #compute the bitwise xor matrix
    M1 = bitxormatrix(genl1)
    M2 = np.triu(bitxormatrix(genl2),1) 

    for i in range(m-1):
        for j in range(i+1, m):
            [r,c] = np.where(M2 == M1[i,j])
            for k in range(len(r)):
                VT[(i)*n + r[k]] = 1;
                VT[(i)*n + c[k]] = 1;
                VT[(j)*n + r[k]] = 1;
                VT[(j)*n + c[k]] = 1;
                
                if M is None:
                    M = np.copy(VT)
                else:
                    M = np.concatenate((M, VT), 1)
                
                VT = np.zeros((n*m,1), int)
    
    return M
```

Sau đó ở trong trang chính soạn thảo latex cần chèn code đó, sử dụng lệnh 

```tex
\lstinputlisting{}
```

Đầy đủ lại đoạn mã tex: 

```tex
\documentclass{article}

\usepackage{listings}

\begin{document}

\lstinputlisting{python.m}

\end{document}
```

---

### Ý thứ ba: Theo kiểu ngôn ngữ lập trình đó 

Thêm `[language=...]` ở bên cạnh lệnh đó. 

+ Với cách chèn trực tiếp: 

```tex
% This document is compiled using pdfLaTeX
% You can switch XeLaTeX/pdfLaTeX/LaTeX/LuaLaTeX in Settings

\documentclass{article}

\usepackage{listings}

\begin{document}

\begin{lstlisting}[language=Python]
import numpy as np
    
def incmatrix(genl1,genl2):
    m = len(genl1)
    n = len(genl2)
    M = None #to become the incidence matrix
    VT = np.zeros((n*m,1), int)  #dummy variable
    
    #compute the bitwise xor matrix
    M1 = bitxormatrix(genl1)
    M2 = np.triu(bitxormatrix(genl2),1) 

    for i in range(m-1):
        for j in range(i+1, m):
            [r,c] = np.where(M2 == M1[i,j])
            for k in range(len(r)):
                VT[(i)*n + r[k]] = 1;
                VT[(i)*n + c[k]] = 1;
                VT[(j)*n + r[k]] = 1;
                VT[(j)*n + c[k]] = 1;
                
                if M is None:
                    M = np.copy(VT)
                else:
                    M = np.concatenate((M, VT), 1)
                
                VT = np.zeros((n*m,1), int)
    
    return M
\end{lstlisting}

\end{document}
```

+ Với cách chèn gián tiếp cũng tương tự với cách chèn trực tiếp trên: 

```tex
\documentclass{article}

\usepackage{listings}

\begin{document}

\lstinputlisting[language=Python]{python.m}

\end{document}
```

---

### Ý thứ tư: Ghi chú (caption) đoạn mã đó  

#### Ý thứ tư chấm một: Mặc định cơ bản

Thêm **caption=...** vào trong `[]` được ngăn cách bởi dấu **,** : 

```tex
\documentclass{article}

\usepackage{listings}

\begin{document}

\lstinputlisting[language=Python, caption=Python example]{python.m}

\end{document}
```

Theo mặc định, dòng caption sẽ nằm trên dòng đoạn mã. 

#### Ý thứ tư chấm hai: Dòng caption nằm bên dưới đoạn mã

Để dòng caption này nằm bên dưới đoạn mã ta sẽ . . .

. . .

```tex
\documentclass{article}

\usepackage{listings}

\lstdefinestyle{mystyle}{
  captionpos=b,   
}
\lstset{style=mystyle}
\begin{document}

\lstinputlisting[language=Python , caption=Python example]{python.m}

\end{document}
```

---

### Ý thứ năm: Đóng khung đoạn mã 

Sử dụng **option** `frame=single`: 

```tex
\documentclass{article}

\usepackage{listings}

\lstdefinestyle{mystyle}{
  captionpos=b,   
}
\lstset{style=mystyle}
\begin{document}

\lstinputlisting[language=Python , caption=Python example, frame=single]{python.m}

\end{document}
```

--- 

## Câu hỏi: 

**Câu hỏi 1**: Giữa hai lệnh chèn đoạn mã (display code) giữa `verbatim` và `listings` thì ưu tiên sử dụng môi trường nào hơn ? Vì sao ?

--- 

## Tài liệu tham khảo: 

\[1]: Wikibook: https://en.wikibooks.org/wiki/LaTeX/Source_Code_Listings 

\[2]: Overleaf: https://www.overleaf.com/learn/latex/Code_listing