# Requirement Specification

## Project Scope

### Background

This project focuses on the research and program development of solving linear equations from *FEA (Finite Element Analysis)* drawing on expertise from School of Software Engineering and College of Civil Engineering.

*FEA (Finite Element Analysis)* uses mathematical approximation to simulate real physical systems such as geometry and load conditions. With simple and interacting elements or units, a finite number of unknowns can be used to approximate an infinite unknowns in real system. 

With the development of computer technology, the amount of computer storage is increasing, and the calculation speed is rapidly increasing. However, the scale of the problems to be solved is getting larger and larger, and the requirements for calculation storage and speed are becoming higher and higher. For example, there are hundreds of millions or more of unknown linear equations from problems such as finite element analysis of bridge structural mechanics and atmospheric prediction. In the field of Civil Engineering, the problems of concrete static analysis and bridge structure analysis of structural engineering, tunnel excavation in geotechnical engineering, rock blasting, artificial islands and access roads, and analysis of settlement of large oil storage tanks can all be concluded. Therefore, constructing efficient methods for solving discrete equations is an important part of computational mathematics for solving the finite element linear equations. At present, there are mainly two methods — direct solution method and iterative method. 

For large matrices, the direct solution method requires a large amount of memory, and the amount of calculation is also very large. It usually takes several days or even months. Therefore, in practical applications, the iterative method is currently the main method for solving large-scale linear equations. It can make full use of the properties of the coefficient matrix including less memory occupation, easy calculation and simple program. In the basic iterative solution of linear equations, we mainly study how various basic iterative methods establish iterative schemes, prove iterative convergence conditions, adopt error estimates, and evaluate convergence speed.

In order to improve the calculation efficiency and shorten the calculation time, we also tried to use *CUDA* ™ (Compute Unified Device Architecture), a universal parallel computing architecture platform launched by NVIDIA®, to accelerate the solving of linear equations by using the idea of GPU parallel computing. For the further use of hardware acceleration algorithms, we explored the feasibility of GPU-accelerated deployment in *Kubernetes* to isolate GPU computing services and automatically load balance multi-GPU tasks. 

### Purpose

The purpose of the program is to study and investigate the program efficiency of multiple linear matrix iterative solutions, GPU parallel acceleration ideas, convergence conditions, etc. Based on the above survey, it is expected to provide simple, easy-to-use, and scalable program interfaces for various algorithms, and analyze the various algorithms at different accuracy requirements and operating efficiency at matrix size. For *Jacobi Method* and *Conjugate Gradient Method*, the *CUDA* platform is used to accelerate the above algorithms and analyze the acceleration efficiency. Finally, using these program interfaces, the system is expected to be capable of writing a simple front-end display page, reading the matrix file uploaded by the user, selecting the corresponding parameters for calculation, and displaying the graphs of the efficiency analysis of each algorithm on the display interface. 

In summary, the goal of this project is to place equal emphasis on scientific research and development. General five stages in the scientific research process discovery, analysis, presupposition, research and exploration, and conclusion are included, and so do some methods in software engineering including requirements analysis and modeling, architectural design and detailed design. In the development process, we follow the software development process and principles, employ the process model to solve the chaos in the software process, and implement the software requirement definition and analysis, design, implementation, testing, delivery and maintenance at all stages.

### Target Users

This target users of this project, which is a sub-topic of a scientific research topic, are mainly teachers from the College of Civil Engineering (that is, the project leader); after the final delivery of the product, the user can be a student of civil engineering majors, and all those engineers and students who have linear equations to solve.

### Boundary of the Project

- This project only involves the iterative solution of linear equations, not the direct solution of linear equations.
- This project only provides the program interface of the linear equation solver. It does not provide other operators in the LAPACK linear calculation library such as the least-square method, eigenvalue solver, and matrix factorization.
- This project solves both dense linear equations and sparse linear equations. Only the program interface of the conjugate gradient method is provided for solving sparse linear equations.
- All iterative algorithms have convergence conditions. The coefficient matrix A is usually required to be a symmetric positive definite matrix or strictly diagonally dominant matrix, and it is difficult to give sufficient and necessary conditions in mathematical form. In order to improve the operation efficiency, this project does not detect the convergence conditions of the input matrix, but only checks whether the results converge after the algorithm is iterated.
- This project supports the simultaneous operation of one or more CPU or GPU based iterative or unsteady iterative algorithms, but it is not possible to run the same or iterative algorithm at the same time.
- This project supports users to upload their own matrices, and also supports users to upload execution files to expand the algorithm.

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
            This use case allows users to initialize the linear solver, which  contains some parameters to be appointed. In this phase, users need to choose matrix files or upload a new one, select algorithms, set parameters, and click the start button to start computation.
        </td>
    </tr>
    <tr>
        <td>
            <b>Pre-condition:</b><br> The user has entered the website.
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
            <b>Post-condition:</b><br> The website submits form to the back-end. The background solver acquires enough information and starts computation.
        </td>
    </tr>
</table>

<table>
    <caption style="text-align:left"><b>Tab 2.</b> View Results</caption>
    <tr>
        <td>
            <b>Use Case 2: View Results</b>
        </td>
    </tr>
    <tr>
        <td>
            <b>ID:</b> UC2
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
            This use case allows users to view the analysis results generated by the system, including a line chart showing the comparison between the efficiency of the selected algorithms at different matrix size, as well as a bar chart illustrating the number of iterations of the selected algorithms.
        </td>
    </tr>
    <tr>
        <td>
            <b>Pre-condition:</b><br> The background program has computed the results of the selected algorithms, and the corresponding data has been delivered to the front-end webpage.
        </td>
    </tr>
    <tr>
        <td>
            <b>Flow of Events:</b><br>
            <ol>
                <li>The webpage obatains the statistical data auto-generated by the background program, including the time consumed for different algorithms at different matrix size and the number of iterations of different algorithms.</li>
                <li>The webpage generates a line chart and a bar chart to display the statistical data as mentioned above.</li>
                <li>The users can view the two charts at the left side of the website as soon as the calculation results come out.</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td>
            <b>Exceptions:</b><br>
            <ol>
                <li>If some of the selected algorithms cannot be iterated to convergence, some of the statistical data on the two charts will be missing correspondingly.</li>
        </td>
    </tr>
</table>

<table>
    <caption style="text-align:left"><b>Tab 3.</b> Download Results Use Case</caption>
    <tr>
        <td>
            <b>Use Case 3: Download Results</b>
        </td>
    </tr>
    <tr>
        <td>
            <b>ID:</b> UC3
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
            This use case allows users to download the results of the calculation which is the solution vector of the linear system. The results are written in the txt files, and each file corresponds to the solution of each algorithm.
        </td>
    </tr>
    <tr>
        <td>
            <b>Pre-condition:</b><br>  The background program has computed the results of the selected algorithms, and the results have been written in corresponding txt files.
        </td>
    </tr>
    <tr>
        <td>
            <b>Flow of Events:</b><br>
            <ol>
                <li>The user finds a record he needs in the results table.</li>
                <li>The user click the download button on the record as mentioned above.</li>
                <li>The user selects the path to save the file in the pop-up window of the web page and fill in the filename ha wants to rename the file.</li>
                <li>The user confirms the path and the filename, and click the confirm button to save the txt file.</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td>
            <b>Exceptions:</b><br>
            <ol>
                <li>If some of the selected algorithms cannot be iterated to convergence, the output file will be missing.</li>
            </ol>
        </td>
    </tr>
</table>

<table>
    <caption style="text-align:left"><b>Tab 4.</b> Delete Results Use Case</caption>
    <tr>
        <td>
            <b>Use Case 4: Delete Results</b>
        </td>
    </tr>
    <tr>
        <td>
            <b>ID:</b> UC4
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
            This use case allows users to delete the results of the calculation which has been saved by the user or is regarded as useless for the user.
        </td>
    </tr>
    <tr>
        <td>
            <b>Pre-condition:</b><br>  The background program has computed the results of the selected algorithms, and the results have been written in corresponding txt files.
        </td>
    </tr>
    <tr>
        <td>
            <b>Flow of Events:</b><br>
            <ol>
                <li>The user finds a record he wants to delete in the results table.</li>
                <li>The user click the delete button on the record as mentioned above.</li>
                <li>The record disappears in the results table</li>
            </ol>
        </td>
    </tr>
</table>

<table>
    <caption style="text-align:left"><b>Tab 5.</b> Compute Results Use Case</caption>
    <tr>
        <td>
            <b>Use Case 5: Compute Results</b>
        </td>
    </tr>
    <tr>
        <td>
            <b>ID:</b> UC5
        </td>
    </tr>
    <tr>
        <td>
            <b>Actor:</b> Background Program
        </td>
    </tr>
    <tr>
        <td>
            <b>Description:</b><br> 
            This use case describes the flow of the backgrond program computing the solutions of the linear systems, including reading data, executing particular algorithms, and outputing the solutions of equations as well as the statistical results.
        </td>
    </tr>
    <tr>
        <td>
            <b>Pre-condition:</b><br> The user has set the algorithms and corresponding parameters, and has submitted the form.
        </td>
    </tr>
    <tr>
        <td>
            <b>Flow of Events:</b><br>
            <ol>
                <li>Get the algorithms selected to be executed and the parameters set by users.</li>
                <li>Include(Read Matrix Data)</li>
                <li>Include(Execute Algorithms)</li>
                <li>Include(Output Results)</li>
                <li>Get the runtime statistical data.</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td>
            <b>Exceptions:</b><br>
            <ol>
                <li>If the matirx contains some errors, the background program will not crash, but exit with an error code, and will not generate any result.</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td>
            <b>Post-condition:</b><br> 
            The output statistical data will be delivered to the data analysis component and the file save page.
        </td>
    </tr>
</table>
<table>
    <caption style="text-align:left"><b>Tab 6.</b> Analyse Results Use Case</caption>
    <tr>
        <td>
            <b>Use Case 6: Analyse Results</b>
        </td>
    </tr>
    <tr>
        <td>
            <b>ID:</b> UC6
        </td>
    </tr>
    <tr>
        <td>
            <b>Actor:</b> Background Program
        </td>
    </tr>
    <tr>
        <td>
            <b>Description:</b><br> 
            This use case illustrates the step of the background program analysing the statistical data generated by the analysis program of the background program. It is all about the time consumed to get solutions (including the CPU execution time and the GPU execution time). What's more, it also includes counting the number of the iterations of each algorithm.
        </td>
    </tr>
    <tr>
        <td>
            <b>Pre-condition:</b><br> The user has set the algorithms and corresponding parameters. The execution has been started.
        </td>
    </tr>
    <tr>
        <td>
            <b>Flow of Events:</b><br>
            <ol>
                <li>When the execution of particular algorithm starts, the timer starts, and each time the precision reduces 1/10, the timer returns the time consumed in this phase.</li>
                <li>At the same time, a global variable describing the number of iterations is incremented in each loop.</li>
                <li>When switching to another algorithm, repeat step 1-2, until all algorithms the user selected are executed.</li>
                <li>After all these have been done, aggregate the data and deliver it to the front-end.</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td>
            <b>Exceptions:</b><br>
            <ol>
                <li>If the matirx contains some errors or the background program runs into problems, the analysis program will not crash but exit with an error code, and will not generate any data.</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td>
            <b>Post-condition:</b><br> 
            The analysis data will be delivered to the data analysis component.
        </td>
    </tr>
</table>