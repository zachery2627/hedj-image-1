[final_metrics(1).md](https://github.com/user-attachments/files/36193562/final_metrics.1.md)
# 细胞图像分割

适用对象：C++ 基础比较薄弱、看到多文件工程就发懵的学生。

先学一个“最简单、最直接、尽量拿分”的版本。



## 1. 题目

给你一张灰度图，存在一个 `.txt` 文件里。

List：

1. 读入这张图。
2. 统计每种灰度值出现了多少次，也就是直方图。
3. 在直方图里找两个最高的峰。
4. 在这两个峰之间找最低点，把这个最低点当作阈值 `T`。
5. 用这个阈值把原图变成一个只有 `0` 和 `1` 的掩码图 `mask`。
6. 用原图乘上 `mask`，得到分割后的图 `segmented image`。
7. 计算分割区域的面积、平均灰度、方差。
8. 把结果写到报告文件里。
9. 除了报告，还要把 `mask` 和 `segmented image` 也保存成文本文件。

所以这题最后不是只输出一个数字，而是要输出 3 类结果：

- 报告文件
- 掩码文件 `xxx_mask.txt`
- 分割结果文件 `xxx_seg.txt`

---

## 3. 输入和输出到底长什么样

### 3.1 输入图像文件

例如 `image1.txt` 的格式是：

```text
100 100
33 31 37 33 ...
32 27 28 18 ...
...
```

含义是：

- 第一行：`width height`
- 后面每一行：像素值
- 每个像素值范围是 `0 ~ 255`

题目给的样例是 `image1.txt` 和 `image2.txt`。

---

### 

报告文件内容类似这样：

```text
Optimal Threshold Calculated: 114
Total Cell Area: 450 pixels
Mean Intensity: 184.2
Variance: 45.6
```

也就是说，报告至少要有：

- 阈值
- 面积
- 平均灰度
- 方差

---

### 3.3 另外两个输出文件

如果输入文件叫 `image1.txt`，那么还要额外保存：

- `image1_mask.txt`
- `image1_seg.txt`

这两个文件的格式要和输入图像一样：

- 第一行还是 `width height`
- 后面是每个像素值

其中：

- `mask` 里只能有 `0` 和 `1`
- `seg` 里是分割后的灰度值

---



### 4.1 灰度图

灰度图可以理解成一个二维表格。

- 每个位置有一个像素值
- 像素值越小越黑
- 像素值越大越白

所以这题里，图像本质就是一个二维数组。

---

### 4.2 直方图 histogram

直方图不是图像本身，而是“统计结果”。

它的意思是：

- 灰度值 0 出现了多少次
- 灰度值 1 出现了多少次
- ...
- 灰度值 255 出现了多少次

所以最简单的做法就是开一个长度为 `256` 的数组：

```cpp
int histogram[256];
```

然后每读到一个像素值 `x`，就做：

```cpp
histogram[x]++;
```

---

### 4.3 峰 peak

题目对“峰”的定义不是“看起来像峰就行”，而是很具体：

一个位置 `n` 是峰，当且仅当：

- `histogram[n]`
- 比 `n-10` 到 `n+10` 之间所有其他位置都大

---

### 4.4 谷 valley

找到了两个主要峰以后，在它们中间找“最低的点”，这个点就是阈值 `T`。

所以阈值不是手工给的，而是程序自动算出来的。

---

### 4.5 掩码 mask

掩码是一个和原图一样大小的二维数组，但是里面只放 `0` 或 `1`。

规则是：

- 如果原图像素 `<= T`，那么 `mask = 0`
- 如果原图像素 `> T`，那么 `mask = 1`

这一行一定要强调，很多学生会把大于号写错。

题目明确要求的是：

```text
I(i,j) <= T  ->  M(i,j) = 0
I(i,j) >  T  ->  M(i,j) = 1
```

---

### 4.6 分割图 segmented image

分割图就是：

```text
segmented = image * mask
```

因为 `mask` 只有 `0` 和 `1`：

- 如果 `mask = 1`，原像素保留
- 如果 `mask = 0`，原像素变成 0

所以它的作用是：把不需要的背景抹掉，只留下感兴趣的区域。

---

### 4.7 三个统计量

#### 面积 area

面积就是 `mask` 里面有多少个 `1`。

#### 平均灰度 mean

只统计 `mask == 1` 的那些位置，求平均值。

#### 方差 variance

还是只统计 `mask == 1` 的那些位置，看它们和平均值差多少。

---

## 



先采用下面这套极简策略：

- 只用 `1` 个 `.cpp` 文件
- 不用类
- 不用模板
- 不用运算符重载
- 图像直接用 `vector<vector<int>>`
- 直方图直接用 `vector<int>(256, 0)`
- 用若干个最朴素的小函数来组织代码



---

## 6. 流程图



```text
读入图像
   ->
计算直方图
   ->
找到所有峰
   ->
选出最高的两个峰
   ->
在两个峰之间找谷值 threshold
   ->
生成 mask
   ->
生成 segmented image
   ->
计算 area / mean / variance
   ->
写 report
   ->
写 mask 文件
   ->
写 seg 文件
```

---

```c++
#include <algorithm>
#include <fstream>
#include <iomanip>
#include <iostream>
#include <stdexcept>
#include <string>
#include <vector>

using namespace std;

vector<vector<int>> read_image(string& filename, int& width, int& height)
{
    ifstream fin(filename);
    fin >> width >> height;
    vector<vector<int>> image(height, vector<int>(width));
  	//int image[height][width];
    for (int row = 0; row < height; row++) {
        for (int col = 0; col < width; col++) {
            fin >> image[row][col];
        }
    }
    return image;
}

void write_image(const string& filename, const vector<vector<int>>& image, int width, int height)
{
    ofstream fout(filename);
    if (!fout) {
        throw runtime_error("Cannot open output image file: " + filename);
    }

    fout << width << " " << height << "\n";
    for (int row = 0; row < height; row++) {
        for (int col = 0; col < width; col++) {
            fout << image[row][col];
            if (col != width - 1) {
                fout << " ";
            }
        }
        fout << "\n";
    }
}

vector<int> compute_histogram(vector<vector<int>>& image, int width, int height)
{
    vector<int> histogram(256, 0);
    for (int row = 0; row < height; row++) {
        for (int col = 0; col < width; col++) {
            histogram[image[row][col]]++;
        }
    }
    return histogram;
}

bool is_peak(vector<int>& histogram, int index)
{
    int left = max(0, index - 10);
    int right = min(255, index + 10);
    for (int i = left; i <= right; i++) {
        if (i == index) {
            continue;
        }
        if (histogram[index] <= histogram[i]) {
            return false;
        }
    }
    return true;
}

vector<int> find_all_peaks(vector<int>& histogram)
{
    vector<int> peaks;
    for (int i = 0; i < 256; i++) {
        if (is_peak(histogram, i)) {
            peaks.push_back(i);
        }
    }
    return peaks;
}

void pick_two_highest_peaks(vector<int>& histogram, vector<int>& peaks, int& peak1, int& peak2)
{
    peak1 = peaks[0];
    peak2 = peaks[1];
    if (histogram[peak2] > histogram[peak1]) {
        swap(peak1, peak2);
    }
    for (int i = 2; i < peaks.size(); i++) {
        int current = peaks[i];
        if (histogram[current] > histogram[peak1]) {
            peak2 = peak1;
            peak1 = current;
        } else if (histogram[current] > histogram[peak2]) {
            peak2 = current;
        }
    }
}

int find_valley(vector<int>& histogram, int peak1, int peak2)
{
    int left = min(peak1, peak2);
    int right = max(peak1, peak2);
    int valley = left;
    for (int i = left + 1; i <= right; i++) {
        if (histogram[i] < histogram[valley]) {
            valley = i;
        }
    }
    return valley;
}

vector<vector<int>> build_mask(const vector<vector<int>>& image, int width, int height, int threshold)
{
    vector<vector<int>> mask(height, vector<int>(width, 0));

    for (int row = 0; row < height; row++) {
        for (int col = 0; col < width; col++) {
            if (image[row][col] > threshold) {
                mask[row][col] = 1;
            } else {
                mask[row][col] = 0;
            }
        }
    }

    return mask;
}

vector<vector<int>> build_segmented(const vector<vector<int>>& image, const vector<vector<int>>& mask, int width, int height)
{
    vector<vector<int>> segmented(height, vector<int>(width, 0));

    for (int row = 0; row < height; row++) {
        for (int col = 0; col < width; col++) {
            segmented[row][col] = image[row][col] * mask[row][col];
        }
    }

    return segmented;
}

int compute_area(const vector<vector<int>>& mask, int width, int height)
{
    int area = 0;

    for (int row = 0; row < height; row++) {
        for (int col = 0; col < width; col++) {
            area += mask[row][col];
        }
    }

    return area;
}

double compute_mean(const vector<vector<int>>& segmented, const vector<vector<int>>& mask, int width, int height)
{
    int area = compute_area(mask, width, height);
    if (area == 0) {
        throw runtime_error("Cell area is 0, so mean intensity cannot be computed");
    }

    double sum = 0.0;
    for (int row = 0; row < height; row++) {
        for (int col = 0; col < width; col++) {
            if (mask[row][col] == 1) {
                sum += segmented[row][col];
            }
        }
    }

    return sum / area;
}

double compute_variance(const vector<vector<int>>& segmented, const vector<vector<int>>& mask, int width, int height, double mean)
{
    int area = compute_area(mask, width, height);
    if (area == 0) {
        throw runtime_error("Cell area is 0, so variance cannot be computed");
    }

    double sum = 0.0;
    for (int row = 0; row < height; row++) {
        for (int col = 0; col < width; col++) {
            if (mask[row][col] == 1) {
                double diff = segmented[row][col] - mean;
                sum += diff * diff;
            }
        }
    }

    return sum / area;
}

void write_report(const string& filename, int threshold, int area, double mean, double variance)
{
    ofstream fout(filename);
    if (!fout) {
        throw runtime_error("Cannot open output report file: " + filename);
    }

    fout << fixed << setprecision(3);
    fout << "Optimal Threshold Calculated: " << threshold << "\n";
    fout << "Total Cell Area: " << area << " pixels\n";
    fout << "Mean Intensity: " << mean << "\n";
    fout << "Variance: " << variance << "\n";
}

string make_output_filename(const string& input_filename, const string& suffix)
{
    size_t pos = input_filename.rfind(".txt");
    if (pos != string::npos && pos == input_filename.size() - 4) {
        return input_filename.substr(0, pos) + suffix;
    }
    return input_filename + suffix;
}

int main()
{
        string input_image_file = 'temp1.txt';
        string report_file = 'report_temp1.txt';
        int width = 0;
        int height = 0;
        vector<vector<int>> image = read_image(input_image_file, width, height);
        vector<int> histogram = compute_histogram(image, width, height);
  
        vector<int> peaks = find_all_peaks(histogram);

        int peak1 = 0;
        int peak2 = 0;
        pick_two_highest_peaks(histogram, peaks, peak1, peak2);

        int threshold = find_valley(histogram, peak1, peak2);

        vector<vector<int>> mask = build_mask(image, width, height, threshold);
        vector<vector<int>> segmented = build_segmented(image, mask, width, height);

        int area = compute_area(mask, width, height);
        double mean = compute_mean(segmented, mask, width, height);
        double variance = compute_variance(segmented, mask, width, height, mean);

        write_report(report_file, threshold, area, mean, variance);
        write_image(make_output_filename(input_image_file, "_mask.txt"), mask, width, height);
        write_image(make_output_filename(input_image_file, "_seg.txt"), segmented, width, height);

    return 0;
}

```





### 8.1 `read_image()`

职责：从文件里把图像读出来。

它做了 3 件事：

1. 打开文件
2. 读 `width` 和 `height`
3. 按行按列把像素读进二维 `vector`

---

### 8.2 `write_image()`

职责：把 `mask` 或 `segmented image` 写回文本文件。

它和 `read_image()` 正好是反过来的：

- 第一行写 `width height`
- 后面按行写像素

---

### 8.3 `compute_histogram()`

职责：统计每个灰度值出现多少次。

因为题目已经说了是 8 位灰度图，所以最简单就是固定 256 个桶。

```cpp
vector<int> histogram(256, 0);
```

然后遍历所有像素：

```cpp
histogram[image[row][col]]++;
```

这部分非常适合训练学生对“计数数组”的理解。

---

### 8.4 `is_peak()`

职责：判断一个位置是不是峰。

这是整道题最容易写错的逻辑之一。

要强调两点：

1. 不是只和左右一个数比
2. 而是要和前后 10 个范围内的所有位置比

最朴素但最稳的写法就是：

- 先算出左边界 `max(0, index - 10)`
- 再算出右边界 `min(255, index + 10)`
- 把这个范围里所有别的位置都检查一遍

只要有一个位置不比它小，它就不是峰。

---

### 8.5 `find_all_peaks()`

职责：把所有满足条件的峰都找出来。

做法就是把 `0 ~ 255` 都扫一遍，凡是 `is_peak()` 为真，就存起来。

题目不是让你“肉眼看两个峰”，而是让你先找到所有峰，再从里面选最大的两个。

---

### 8.6 `pick_two_highest_peaks()`

职责：从所有峰里面选出最高的两个。

这一步很像“找数组里最大的两个数”。

```text
5 9 3 7 12 8
```

先找最大，再找第二大。

这里的“大小”不是比较峰的位置，而是比较：

```cpp
histogram[peak]
```

---

### 8.7 `find_valley()`

职责：在两个峰之间找最小值的位置。

这一段其实很简单：

- 先确定左右端点
- 然后遍历中间所有位置
- 找出直方图值最小的下标

这个下标就是阈值 `threshold`

---

### 8.8 `build_mask()`

职责：生成只含 `0/1` 的掩码图。

逻辑一定要和题目原文对齐：

```cpp
if (image[row][col] > threshold)
    mask[row][col] = 1;
else
    mask[row][col] = 0;
```

不要写成 `>=`。

---

### 8.9 `build_segmented()`

职责：做逐像素相乘。

因为 `mask` 是 `0/1`，所以：

```cpp
segmented[row][col] = image[row][col] * mask[row][col];
```

就够了。

---

### 8.10 `compute_area()`

职责：统计 `mask` 里有多少个 `1`。

因为 `mask` 只有 `0` 和 `1`，所以直接把它们加起来就行：

```cpp
area += mask[row][col];
```

这比写一堆 `if` 还更直接。

---

### 8.11 `compute_mean()`

职责：只在 `mask == 1` 的位置计算平均值。

写法是：

- 先求和
- 再除以面积

这里可以再次强调：

平均值不是对整张图求，而是只对分割出来的区域求。

---

### 8.12 `compute_variance()`

职责：只在 `mask == 1` 的位置计算方差。

公式是：

```text
variance = 平方差之和 / area
```

代码里最关键的两步：

```cpp
double diff = segmented[row][col] - mean;
sum += diff * diff;
```

---

### 8.13 `write_report()`

职责：把最终答案写到报告文件里。

---

## 9. 运行方法

如果在当前项目根目录下，可以这样编译：

```bash
g++ -std=c++17 teaching_materials/simple_image_metrics.cpp -o simple_image_metrics
```

运行：

```bash
./simple_image_metrics image1.txt simple_report1.txt
./simple_image_metrics image2.txt simple_report2.txt
```

运行后会得到：

- `simple_report1.txt` 或 `simple_report2.txt`
- `image1_mask.txt` / `image1_seg.txt`
- `image2_mask.txt` / `image2_seg.txt`

在当前仓库里用这份简化版程序测试过，得到的结果是：

- `image1.txt`：threshold = `43`，area = `751`，mean = `200.012`，variance = `98.262`
- `image2.txt`：threshold = `44`，area = `753`，mean = `200.157`，variance = `171.580`



---


