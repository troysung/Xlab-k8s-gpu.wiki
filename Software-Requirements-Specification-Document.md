# Requirement Specification

## Project Scope

### Background

本项目是 Xlab 与土木工程学院合作的关于有限元分析的线性方程组求解问题的研究和程序开发。

有限元分析 (FEA, Finite Element Analysis) 利用数学近似的方法对真实物理系统（几何和载荷工况）进行模拟。利用简单而又相互作用的元素（即单元），就可以用有限数量的未知量去逼近无限未知量的真实系统。

随着计算机技术的发展，计算机的存储量日益增大，计算速度也迅速提高，可是，需要求解的问题的规模也越来越大，对计算存储和速度的要求也越来越高。譬如，从桥梁结构力学有限元分析法和大气预测等问题中来的线性方程组的未知量有上亿个，甚至更多。而在土木工程领域，结构工程的混凝土静力分析、桥梁结构分析问题，岩土工程中的隧道开挖、岩石爆破、人工岛和进海路、大型储油罐沉降分析等问题，最终都可归结于有限元线性方程组的求解问题。因此，构造高效率的求解离散方程的方法是计算数学的重要内容。目前主要有直接求解法和迭代法两种方法。

针对大型矩阵的求解问题，直接求解法需要很大的内存空间，计算量也非常大，通常需要几天甚至几个月。因此在实际应用中，迭代法是目前求解大规模线性方程组的主要方法，它能够充分利用系数矩阵的性质，占用内存少、运算方便、计算程序也较为简单。在线性方程组的基本迭代解法中，我们主要研究各类基本迭代方法如何建立迭代格式、迭代的收敛条件、误差估计和收敛速度等问题。

为了提高计算效率，缩短计算时间，我们在项目中还尝试了使用 NVIDIA® 推出的通用并行计算架构平台 CUDA™ (Compute Unified Device Architecture)，使用 GPU 并行计算的思路来加速线性方程组求解算法；针对进一步使用硬件加速算法，我们探讨了 GPU 加速部署在 Kubernetes 的可行性，实现将 GPU 运算服务隔离，并对多 GPU 任务自动负载均衡。

### Purpose

研究调查多种线性矩阵迭代解法的程序效率、GPU 并行加速思路、收敛条件等，在上述调研的基础上提供简单、易用、可扩展的各个算法的程序接口，并分析各种算法在不同精度要求和矩阵大小下的运行效率。对于雅可比法和共轭梯度法，使用 CUDA 平台对上述算法进行加速，分析加速效率。最后，运用上述程序接口，编写一个简单的前端展示页面，读取用户上传的矩阵文件，选定相应参数进行计算，并在展示界面展示各算法运行效率分析的图表。

综上所述，本项目的目标是科研和开发并重，即既有科研流程中的发现问题、分析问题、预设方案、研究探索、得出结论这样五个阶段，也有软件工程课程的分析方法，包括软件需求分析和建模、软件概要设计和详细设计的过程。在开发过程中，我们遵循软件开发的流程和原则，使用过程模型来解决软件过程中的混乱，在各个阶段实现了软件的需求定义与分析、设计、实现、测试、交付和维护。

### Target Users

本项目作为一个科研课题的子课题，目标用户主要是土木工程学院的老师（即项目负责人）；在产品最终交付后，用户可以是土木工程专业的学生，以及一切有线性方程组求解需求的工程人员和学生。

### Boundary of the Project

- 本项目只涉及线性方程组的迭代解法，而不涉及线性方程组的直接解法；
- 本项目只提供了线性方程组求解算子 (linear solver) 的程序接口，而不提供 LAPACK 线性计算库中其它算子如最小二乘法 (least-square solver) 、特征值求解 (eigenvalue solver) 及矩阵分解 (factorization solver) 等算子的程序接口。
- 本项目既有对稠密线性方程组的求解，也有对稀疏线性方程组的求解，对于稀疏线性方程组的求解只提供了共轭梯度解法的程序接口；
- 所有迭代算法都有收敛条件（通常要求系数矩阵 A 为对称正定矩阵或严格对角占优矩阵，并且很难在数学形式上给出充分必要条件）；本项目为了提高运行效率，不对输入的矩阵进行收敛条件的检测，而只在算法迭代完之后检查结果是否收敛；
- 本项目支持同时运行一种或多种基于 CPU 或 GPU 的定常迭代算法或不定常迭代算法，但不可以同时运行定常迭代算法或不定常迭代算法；
- 本项目的矩阵数据支持用户自己上传，同时前端界面支持用户上传执行文件来拓展算法。

## Use Case Analysis

![UseCaseDiagram1](https://github.com/1751200/Xlab-k8s-gpu/blob/master/images/UseCaseDiagram1.png)

<table>
    <caption style="text-align:left"><b>Tab 1.</b> Initialize Solver Use Case</caption>
    <tr>
        <td>
            <b>Use Case 1: Initialize Solver</b>
        </td>
    </tr>
    <tr>
        <td>
            <b>ID:</b> UC1
        </td>
    </tr>
    <tr>
        <td>
            <b>Actor:</b> User
        </td>
    </tr>
    <tr>
        <td>
            <b>Description:</b><br> 
            This use case allows users to initialize the linear solver, which  contains some parameters to be appointed. In this phase, users need to choose matrix files or upload a new one, select algorithms, set parameters, and press start button to start computation.
        </td>
    </tr>
    <tr>
        <td>
            <b>Pre-condition:</b> The user has entered the website.
        </td>
    </tr>
    <tr>
        <td>
            <b>Flow of Events:</b><br>
            <ol>
                <li>Include(Select Matrix Files)</li>
                <li>Include(Select Algorithms)</li>
                <li>Include(Set Parameters)</li>
                <li>Include(Start Computation)</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td>
            <b>Exceptions:</b><br>
            <ol>
                <li>If the size of the matrix in the selected matrix file is inconsistent with that of the matrix in parameters settings, the system will throw an error and inform the user to reset the size parameter or to reselect the matrix file.</li>
                <li>If there are no algorithms selected before the user presses the start button, the system will throw an error and inform the user to select at least one algorithm (either stationary iteraition or non-stationary iteration algorithm).</li>
                <li>If the user does not fill in some of the parameter field before he presses the start button, the system will throw an error and inform the user to fill in the required field.</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td>
            <b>Post-condition:</b> The website submits form to the back-end. The background solver acquires enough information and starts computation.
        </td>
    </tr>
</table>

