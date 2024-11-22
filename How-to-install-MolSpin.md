<h2>Linux</h2>
<p>This software package relies on the <a href="http://arma.sourceforge.net/" target="_blank">Armadillo C++ Linear Algebra Library</a>, which needs to be installed on the system prior to compilation of the MolSpin application. Furthermore, it is suggested that <a href="https://www.openblas.net/" target="_blank">OpenBLAS</a> and LAPACK are also installed on the system, and you should make sure that they are recognized by Armadillo when installing that package (when you install Armadillo it will tell you whether it has detected those packages).</p>

<p>You can use other high-speed math libraries like Intel MKL instead of OpenBLAS, but you may need to modify the makefile in that case. Note also if you are not using OpenBLAS that you need to change main.cpp: import and usage of the function "openblas_set_num_threads" should be removed (it is just 2 lines that should be removed).</p>

<p>To compile the MolSpin application, enter the folder containing makefile and main.cpp in a terminal, and type <b>make</b>. If everything works, you will then have the executable file called "molspin" in the folder. If it does not work, you may need to change the makefile or configure your Armadillo installation.</p>

<p>Note that installation (or rather compilation) of MolSpin does not generate any files outside the MolSpin folder containing the source code.</p>

<h2>Windows</h2>
<p>
    In Windows, using the Windows Subsystem for Linux (WSL) or Cygwin for compiling and running MolSpin would be easiest. 
    The WSL setup should be available in the Windows app store and, most of the time, installed on the system. 
    When Ubuntu is used here, the installation is straightforward. 
    The following commands should be used to install the correct environment:
</p>
<div style="margin-top: 20px;"></div>

<!-- Code block for the commands -->
<pre><code>
sudo apt update     // Updating Ubuntu
sudo apt upgrade    // Upgrading Ubunutu, these two commands are done to get 
                // the most recent Ubunutu version and compilers.
apt-cache search openblas // to see what openblas version is available
sudo apt-get install liblapack-dev // Get LAPACK library.
sudo apt-get install libblas-dev  // Get OPENBLAS library.
sudo apt-get install libboost-dev // Installs files for the Boost C++ libraries.
sudo apt-get install libarmadillo-dev // Get Armadillo.
</code></pre>

<!-- Optional CSS to style the code block -->
<style>
    pre {
        background-color: #f5f5f5;
        padding: 15px;
        border: 1px solid #ddd;
        border-radius: 5px;
        font-size: 14px;
        line-height: 1.5;
        overflow-x: auto;
    }
    code {
        color: #d14;
        font-family: Consolas, "Courier New", monospace;
    }
</style>

<h2>Testing your MolSpin installation</h2>
<p>Once MolSpin is installed, you should check that everything works by running <b>make test</b> (provided you are using a Linux terminal).</p>