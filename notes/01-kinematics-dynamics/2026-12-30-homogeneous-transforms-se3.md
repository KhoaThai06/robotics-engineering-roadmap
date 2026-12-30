# 01. Phép biến đổi thuần nhất SE(3), khung tọa độ & ma trận quay SO(3)

- **Ngày:** 2026-12-30
- **Track:** `01-kinematics-dynamics` — Toán học, Động học & Động lực học Robot
- **Thời lượng đọc:** ~18 phút

---

## Mục tiêu bài học

- Hiểu rõ ý nghĩa hình học của **ma trận quay** $R \in SO(3)$ và ba tính chất bắt buộc (trực chuẩn, định thức bằng $+1$).
- Xây dựng và diễn giải đúng **ma trận biến đổi thuần nhất** $T \in SE(3)$ biểu diễn tư thế (*pose*) của một khung tọa độ vật rắn trong không gian 3D.
- Phân biệt chính xác quy tắc **nhân trái** (quay quanh trục cố định *fixed/world frame*) và **nhân phải** (quay quanh trục cục bộ *body/tool frame*) khi ghép nhiều phép biến đổi.
- Biết cách tính nhanh **nghịch đảo** $T^{-1}$ mà không cần gọi hàm nghịch đảo ma trận tổng quát trong vòng điều khiển thời gian thực.

---

## Nền tảng lý thuyết & công thức toán học

### 1. Ma trận quay $R \in SO(3)$

Giả sử có khung tọa độ cố định $\{s\}$ (*space/world frame*) và khung gắn trên vật rắn $\{b\}$ (*body frame*). Các vector đơn vị $\hat{x}_b, \hat{y}_b, \hat{z}_b$ của $\{b\}$ được biểu diễn trong $\{s\}$ tạo thành các cột của ma trận quay $R_{sb}$:

$$
R_{sb} = \begin{bmatrix} \hat{x}_b & \hat{y}_b & \hat{z}_b \end{bmatrix} =
\begin{bmatrix}
r_{11} & r_{12} & r_{13} \\
r_{21} & r_{22} & r_{23} \\
r_{31} & r_{32} & r_{33}
\end{bmatrix} \in SO(3)
$$

Tập hợp **Special Orthogonal Group** $SO(3)$ được định nghĩa bởi:

$$
SO(3) = \left\{ R \in \mathbb{R}^{3 \times 3} \;\middle|\; R^T R = I,\; \det(R) = +1 \right\}
$$

- Điều kiện $R^T R = I$ đảm bảo các cột đôi một vuông góc và có độ dài đơn vị (bảo toàn khoảng cách và góc).
- Điều kiện $\det(R) = +1$ loại bỏ phép phản xạ gương (*reflection*, có $\det = -1$), giữ nguyên quy tắc bàn tay phải.
- **Hệ quả quan trọng:** Nghịch đảo của ma trận quay chính là chuyển vị của nó:

$$
R^{-1} = R^T, \qquad R_{bs} = R_{sb}^T
$$

Ba phép quay cơ bản quanh các trục $x, y, z$ một góc $\theta$:

$$
R_x(\theta) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & c\theta & -s\theta \\ 0 & s\theta & c\theta \end{bmatrix},\quad
R_y(\theta) = \begin{bmatrix} c\theta & 0 & s\theta \\ 0 & 1 & 0 \\ -s\theta & 0 & c\theta \end{bmatrix},\quad
R_z(\theta) = \begin{bmatrix} c\theta & -s\theta & 0 \\ s\theta & c\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}
$$

(với $c\theta = \cos\theta$, $s\theta = \sin\theta$).

### 2. Ma trận biến đổi thuần nhất $T \in SE(3)$

Một vật rắn vừa có **hướng** ($R_{sb} \in SO(3)$) vừa có **vị trí gốc tọa độ** ($p_{sb} \in \mathbb{R}^3$). Thay vì tách thành hai bước $p_s = R_{sb} p_b + p_{sb}$, ta gom chung vào **Special Euclidean Group** $SE(3)$:

$$
T_{sb} = \begin{bmatrix} R_{sb} & p_{sb} \\ \mathbf{0}_{1\times 3} & 1 \end{bmatrix} \in SE(3)
$$

Khi biểu diễn một điểm $p$ dưới dạng **tọa độ thuần nhất** $\tilde{p} = \begin{bmatrix} p_x & p_y & p_z & 1 \end{bmatrix}^T$:

$$
\tilde{p}_s = T_{sb}\,\tilde{p}_b
$$

Còn đối với **vector tự do** (vận tốc, lực, hướng tia camera), phần tử thứ 4 bằng $0$ để tịnh tiến không làm ảnh hưởng:

$$
\tilde{v}_s = T_{sb}\begin{bmatrix} v_b \\ 0 \end{bmatrix} = \begin{bmatrix} R_{sb} v_b \\ 0 \end{bmatrix}
$$

### 3. Quy tắc khử chỉ số (*Index Cancellation*) và nghịch đảo nhanh

Khi chuỗi khung tọa độ nối tiếp nhau $\{s\} \to \{b\} \to \{c\}$, phép nhân ma trận tuân theo quy tắc khử chỉ số kề nhau:

$$
T_{sc} = T_{sb}\,T_{bc}
$$

Và công thức **nghịch đảo giải tích** (chỉ tốn $9$ phép nhân, không cần phân rã LU):

$$
T_{bs} = T_{sb}^{-1} = \begin{bmatrix} R_{sb}^T & -R_{sb}^T p_{sb} \\ \mathbf{0}_{1\times 3} & 1 \end{bmatrix}
$$

### 4. Nhân trái (*Pre-multiplication*) vs. Nhân phải (*Post-multiplication*)

- **Nhân trái** $T_{\text{new}} = T_{\Delta}\,T_{sb}$: biến đổi tương đối $T_{\Delta}$ được đo trong **khung cố định** $\{s\}$ (*World / Base*).
- **Nhân phải** $T_{\text{new}} = T_{sb}\,T_{\Delta}$: biến đổi tương đối $T_{\Delta}$ được đo trong **khung hiện tại** $\{b\}$ (*Tool / End-Effector*).

Ví dụ trên tay máy hàn/gắp: muốn **tiến dọc theo trục $+Z$ của mũi kẹp (TCP)** $50\text{ mm}$ thì **bắt buộc nhân phải** với $T_{\text{trans}}(0, 0, 0.05)$; nếu nhân trái, robot sẽ nâng thẳng lên theo trục $+Z$ của mặt sàn nhà xưởng!

---

## Sơ đồ chuỗi khung tọa độ trong cell robot công nghiệp

```mermaid
flowchart LR
    W["World / Base Frame {w}"] -- "T_wb (Động học thuận FK)" --> F["Flange Frame {f}"]
    F -- "T_ft (TCP Calibration)" --> T["Tool / TCP Frame {t}"]
    W -- "T_wc (Hand-Eye Calibration)" --> C["Camera Frame {c}"]
    C -- "T_co (6D Pose Estimation)" --> O["Object Frame {o}"]
    O -. "Mục tiêu gắp: T_wo = T_wc · T_co\nĐích Flange: T_wf = T_wo · T_ot · inv(T_ft)" .-> F
```

---

## Ví dụ code thực chiến

### C++ (`Eigen`) — Tính tư thế đích cho Flange từ kết quả camera 6D

```cpp
#include <Eigen/Dense>
#include <iostream>
#include <iomanip>

// Tạo ma trận SE(3) từ góc quay R và vector tịnh tiến p
Eigen::Matrix4d makeTransform(const Eigen::Matrix3d& R, const Eigen::Vector3d& p) {
    Eigen::Matrix4d T = Eigen::Matrix4d::Identity();
    T.block<3, 3>(0, 0) = R;
    T.block<3, 1>(0, 3) = p;
    return T;
}

// Nghịch đảo giải tích SE(3) nhanh, ổn định số cho vòng điều khiển RT
Eigen::Matrix4d invertSE3(const Eigen::Matrix4d& T) {
    Eigen::Matrix4d T_inv = Eigen::Matrix4d::Identity();
    Eigen::Matrix3d Rt = T.block<3, 3>(0, 0).transpose();
    T_inv.block<3, 3>(0, 0) = Rt;
    T_inv.block<3, 1>(0, 3) = -Rt * T.block<3, 1>(0, 3);
    return T_inv;
}

// Kiểm tra ma trận quay hợp lệ thuộc SO(3)
bool isValidSO3(const Eigen::Matrix3d& R, double tol = 1e-6) {
    double ortho_err = (R.transpose() * R - Eigen::Matrix3d::Identity()).norm();
    double det_err = std::abs(R.determinant() - 1.0);
    return (ortho_err < tol) && (det_err < tol);
}

int main() {
    // 1. T_wc: Camera gắn cố định phía trên bàn làm việc (Eye-to-Hand)
    Eigen::Matrix3d R_wc = Eigen::AngleAxisd(M_PI, Eigen::Vector3d::UnitX()).toRotationMatrix();
    Eigen::Matrix4d T_wc = makeTransform(R_wc, Eigen::Vector3d(0.50, 0.10, 0.80));

    // 2. T_co: Pose vật thể nhận từ camera (mét)
    Eigen::Matrix3d R_co = Eigen::AngleAxisd(M_PI / 6.0, Eigen::Vector3d::UnitZ()).toRotationMatrix();
    Eigen::Matrix4d T_co = makeTransform(R_co, Eigen::Vector3d(0.05, -0.02, 0.65));

    // 3. T_ft: Offset TCP của đầu kẹp so với mặt bích (flange)
    Eigen::Matrix4d T_ft = makeTransform(Eigen::Matrix3d::Identity(), Eigen::Vector3d(0.0, 0.0, 0.145));

    // 4. Tư thế vật thể trong hệ World và mục tiêu gắp cho Flange
    Eigen::Matrix4d T_wo = T_wc * T_co;
    Eigen::Matrix4d T_wf_grasp = T_wo * invertSE3(T_ft);

    // 5. Điểm tiếp cận (pre-grasp) lùi lại 80 mm dọc trục Z của TCP (nhân phải)
    Eigen::Matrix4d T_approach_local = makeTransform(Eigen::Matrix3d::Identity(), Eigen::Vector3d(0.0, 0.0, -0.08));
    Eigen::Matrix4d T_wf_pregrasp = T_wf_grasp * T_approach_local;

    std::cout << std::fixed << std::setprecision(4);
    std::cout << "Valid SO(3): " << std::boolalpha
              << isValidSO3(T_wf_grasp.block<3, 3>(0, 0)) << "\n";
    std::cout << "Pre-grasp flange pose (T_wf_pregrasp):\n" << T_wf_pregrasp << "\n";
    std::cout << "Grasp flange pose (T_wf_grasp):\n" << T_wf_grasp << "\n";
    return 0;
}
```

### Python (`numpy`) — Kiểm tra sai số trực chuẩn hóa sau nhiều bước tích lũy

```python
import numpy as np

def rot_z(theta_rad: float) -> np.ndarray:
    c, s = np.cos(theta_rad), np.sin(theta_rad)
    return np.array([[c, -s, 0.0],
                     [s,  c, 0.0],
                     [0.0, 0.0, 1.0]])

def reorthogonalize_so3(R: np.ndarray) -> np.ndarray:
    """Chiếu ma trận quay bị trôi số học trở về SO(3) bằng SVD."""
    U, _, Vt = np.linalg.svd(R)
    R_clean = U @ Vt
    if np.linalg.det(R_clean) < 0:
        U[:, -1] *= -1.0
        R_clean = U @ Vt
    return R_clean

# Mô phỏng nhân tích lũy 100.000 bước góc nhỏ (tránh floating-point drift)
R_step = rot_z(np.deg2rad(0.36))
R_acc = np.eye(3)
for _ in range(100_000):
    R_acc = R_acc @ R_step

print("Sai số trực chuẩn trước khi chuẩn hóa:", np.linalg.norm(R_acc.T @ R_acc - np.eye(3)))
R_fixed = reorthogonalize_so3(R_acc)
print("Sai số trực chuẩn sau SVD:", np.linalg.norm(R_fixed.T @ R_fixed - np.eye(3)))
print("det(R_fixed):", np.linalg.det(R_fixed))
```

---

## Ứng dụng & lỗi thường gặp trên robot công nghiệp thực tế

1. **Nhầm đơn vị mm và m giữa Robot Controller và ROS/Vision:**
   - Hãng robot công nghiệp (FANUC, KUKA, ABB, UR cũ) thường hiển thị/giao tiếp vị trí bằng **milimét (mm)** (riêng URScript dùng **mét**), còn ROS 2 / TF2 / Eigen chuẩn luôn dùng **mét (m)** và **radian**. Nhầm $1000\times$ có thể khiến tay máy lao thẳng vào bàn gá.
2. **Đảo thứ tự nhân ma trận ($T_{wc} T_{co}$ thành $T_{co} T_{wc}$) hoặc nhầm chiều $T_{wc}$ vs. $T_{cw}$:**
   - Phép nhân trên $SE(3)$ **không giao hoán**. Luôn đặt tên biến theo quy ước `T_<parent><child>` (ví dụ `T_world_cam`, `T_cam_obj`) để mắt thường kiểm tra ngay được quy tắc khử chỉ số (`world_cam * cam_obj = world_obj`).
3. **Trôi số học (*Numerical Drift*) khi tích lũy phép quay trong vòng lặp dài:**
   - Dùng `float32` trên MCU/STM32 nhân tích lũy ma trận $R$ liên tục sau vài phút sẽ làm $\|R^T R - I\|$ lệch khỏi $0$, khiến quỹ đạo bị co giãn hoặc méo. Giải pháp: dùng **Quaternion đơn vị** cho tích phân tư thế, hoặc chiếu lại về $SO(3)$ định kỳ bằng SVD / Gram-Schmidt.
4. **Dùng hàm `T.inverse()` tổng quát thay vì công thức giải tích:**
   - Ngoài việc tốn chu kỳ CPU hơn, khi ma trận bị nhiễu số học nhẹ thì nghịch đảo tổng quát còn làm khuếch đại sai số. Với $SE(3)$, luôn dùng `[R^T, -R^T * p; 0, 1]`.

---

## 3 câu hỏi tự kiểm tra

1. Nếu bạn muốn đầu kẹp (TCP) dịch chuyển lùi lại $50\text{ mm}$ dọc theo trục $+Z$ của **chính đầu kẹp**, bạn cần **nhân trái** hay **nhân phải** ma trận $T_{w,\text{tcp}}$ với $T_{\Delta}$?
   <details>
   <summary>Gợi ý đáp án</summary>
   Phải <strong>nhân phải</strong>: <code>T_new = T_w_tcp * T_delta</code>, vì độ dời được định nghĩa trong khung cục bộ <code>{tcp}</code> hiện tại chứ không phải khung <code>{world}</code>.
   </details>

2. Tại sao ma trận $R = \operatorname{diag}(1, 1, -1)$ thỏa mãn $R^T R = I$ nhưng **không** thuộc $SO(3)$?
   <details>
   <summary>Gợi ý đáp án</summary>
   Vì <code>det(R) = -1</code>. Nó là phép phản xạ gương (đảo hệ tọa độ bàn tay phải thành bàn tay trái), không thể thực hiện bằng chuyển động quay vật rắn thực tế.
   </details>

3. Cho $T_{sb} = \begin{bmatrix} R & p \\ 0 & 1 \end{bmatrix}$ với $R = R_z(90^\circ)$ và $p = [1, 0, 0]^T$. Phần tịnh tiến của $T_{bs} = T_{sb}^{-1}$ có phải là $[-1, 0, 0]^T$ không?
   <details>
   <summary>Gợi ý đáp án</summary>
   <strong>Không.</strong> Theo công thức nghịch đảo giải tích, phần tịnh tiến là <code>-R^T * p</code>. Với <code>R_z(-90°) * [1, 0, 0]^T = [0, -1, 0]^T</code>, nên kết quả đúng là <code>-[0, -1, 0]^T = [0, 1, 0]^T</code>.
   </details>

---

## Tài liệu tham khảo

- Kevin M. Lynch & Frank C. Park, *Modern Robotics: Mechanics, Planning, and Control*, Chapter 3: Rigid-Body Motions.
- John J. Craig, *Introduction to Robotics: Mechanics and Control*, Chapter 2: Spatial Descriptions and Transformations.
- Bruno Siciliano et al., *Robotics: Modelling, Planning and Control*, Chapter 2: Kinematics (Homogeneous Transformations).
- Eigen Documentation — `Eigen::Geometry` & `Eigen::Isometry3d` ([eigen.tuxfamily.org](https://eigen.tuxfamily.org/dox/group__Geometry__Module.html)).
