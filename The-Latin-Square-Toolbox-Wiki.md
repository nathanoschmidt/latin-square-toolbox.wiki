<span style="font-size: 28px; font-weight: bold;">What is the Latin Square Toolbox?</span>

<span style="font-size: 16px;">The <em>Latin Square Toolbox</em> contains software tools for efficiently generating Latin squares and counting their transversals with various user-configurable options. It was built by Nathan Schmidt and Will Unger for the research thesis:</span><a href="http://scholarworks.boisestate.edu/td/1223" target="_default"> 
     <span style="text-indent: 10%; display:inline-block; font-size: 16px;"> Schmidt, Nathan O., "Latin Squares and Their Applications to  Cryptography" (2016). </span>
     <span style="text-indent: 10%; display:inline-block; font-size: 16px;"><em>Boise State University Theses and Dissertations</em>. 1223. </span></a>
     
<span style="font-size: 16px;">This open source release aims to help educate folks on Latin squares and their important applications to cryptography. This version contains three tools: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">0. Latin Square Generator (LSG) </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">1. Latin Square Transversal Counter (LSTC) </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">2. Latin Square Property Checker (LSPC) </span>

<span style="font-size: 16px;">For a description summary of each tool, we invite the reader to see the Summary section of the <a href="https://sourceforge.net/p/latin-square-toolbox/git/ci/master/tree/README" target="_default">README</a>.</span>

<span style="color: red; font-size: 16px"><strong>Important Note</strong>: <em>for this version of the release, the install and clean scripts have only been implemented and tested on Linux with Bash; they are currently not available for Mac OS X and Windows</em>.</span>
<br>

<span style="font-size: 28px; font-weight: bold;">What is a Latin Square?</span>

<span style="font-size: 16px;"><strong>Definition</strong>: A <em>Latin square</em> of order-<em>n</em> is an <em>n</em>-by-<em>n</em> array over a set of <em>n</em> symbols, where every symbol appears exactly once in each row and each column.</span>

<span style="font-size: 16px;"><strong>Definition</strong>: A <em>quasi-group</em> of order-<em>n</em> is a set <em>S</em> of <em>n</em> symbols equipped a binary operation + that obeys the <em>Latin Square Property</em>; that is, for each <em>a</em> and <em>b</em> in <em>S</em>, there exist unique elements <em>x</em> and <em>y</em> in <em>S</em> such that</span>
              <span  style="font-size: 16px; text-indent: 40%; display:inline-block;"> <em> a + x = b </em>      and      <em>y + a = b</em>.</span>
<span style="font-size: 16px;">Basically, this is an algebraic way to say that every element in <em>S</em> is a symbol that appears exactly once in each row and each column of <em>S</em>'s Cayley table (which is a Latin square).</span>

<span style="font-size: 16px;"><strong>Example 0</strong>: The Cayley table of the group of integers with addition modulo 5 is a prime order-5 cyclic Latin square; see image below.  </span>
<p style="text-align:center;"><img src="https://sourceforge.net/p/latin-square-toolbox/wiki/The%20Latin%20Square%20Toolbox%20Wiki/attachment/order5_ls_ct.png" width=80%" /></p>

<span style="font-size: 16px;"><strong>Example 1</strong>: The LSG can generate the prime order-5 cyclic Latin square that encodes the Cayley table of the group of integers with addition modulo 5 and print it in both ordered-triple form and human-readable form; see image below. </span>
<p style="text-align:center;"><img src="https://sourceforge.net/p/latin-square-toolbox/wiki/The%20Latin%20Square%20Toolbox%20Wiki/attachment/order5_ls_form-compare.png" width=80%" /></p>

<span style="font-size: 16px;">An order-<em>n</em> Latin square encodes the Cayley table of an order-<em>n</em> quasi-group. Thus, for every Latin square, there exists a corresponding quasi-group, and for every quasi-group, there exists a corresponding Latin square; so in this sense Latin squares and quasi-groups are equivalent! Therefore, a Latin square encodes features of its representative quasi-group, which is a fundamental algebraic structure for disciplines such as computing, cryptography, and cyber security. </span>

<span style="font-size: 16px;"><strong>Table 0</strong>: Today the number of Latin squares is known up to order-11 and is given by the <a href="https://oeis.org/A002860" target="_default">OEIS Sequence A002860</a>; see table below. </span>
<p style="text-align:center;"><img src="https://sourceforge.net/p/latin-square-toolbox/wiki/The%20Latin%20Square%20Toolbox%20Wiki/attachment/number_ls.png" width=60%" /></p>

<span style="font-size: 16px;">Certain quasi-groups, such as groups and finite fields, are used to construct cryptographic systems such as hash functions or encryption algorithms. For example, such cryptographic systems may be used to protect your passwords, web traffic, and privacy, etc. Certain features of such algebraic structures can impact the computational security of systems. In today's world, it is no secret that cryptography and cyber security are super important! Thus, to create and maintain strong cryptographic systems, it is essential for folks to use the scientific method and the mathematical method to construct and evaluate cryptographic systems and the underlying algebraic structures used to build these systems. It turns out that analyzing a Latin square is equivalent to analyzing its representative quasi-group (and vice-versa).</span>

<span style="font-size: 16px;"><strong>Example 2</strong>: The LSG generates and prints a prime power order-3<sup>2</sup> super-symmetric Latin square that encodes the order-3<sup>2</sup> finite field; see image below. </span>
<p style="text-align:center;"><img src="https://sourceforge.net/p/latin-square-toolbox/wiki/The%20Latin%20Square%20Toolbox%20Wiki/attachment/finite_field_p2_d3.png" width=80%" /></p>

<span style="font-size: 16px;"><strong>Example 3</strong>: The LSG SS mode's recursive lifting-and-merging algorithm applies self-similarity to generate a prime power order-<em>p</em><sup><em>d</em></sup> super-symmetric Latin square. Here, prime order-3 cyclic Latin squares are used as "building blocks" to construct larger prime power order-3<sup>2</sup> and order-3<sup>3</sup> super-symmetric Latin squares that are self-similar; see images below.</span>
<p style="text-align:center;"><img src="https://sourceforge.net/p/latin-square-toolbox/wiki/The%20Latin%20Square%20Toolbox%20Wiki/attachment/supersymmetric_ls_p3_d2.png" width=50%" />
<img src="https://sourceforge.net/p/latin-square-toolbox/wiki/The%20Latin%20Square%20Toolbox%20Wiki/attachment/supersymmetric_ls_p3_d3.png" width=80%" /
</p>

<span style="font-size: 28px; font-weight: bold;">What is a Transversal of a Latin Square?</span>

<span style="font-size: 16px;">In terms of security applications, a paramount feature of a Latin square is the following... </span>

<span style="font-size: 16px;"><strong>Definition</strong>: A <em>transversal</em> of a Latin square is a set of entries which includes exactly one entry from each row and column, and one of each symbol. </span>

<span style="font-size: 16px;"><strong>Example 4</strong>: This prime order-5 cyclic Latin square encodes the group of integers with addition modulo 5 and the 5 entries for one of its transversals is marked in green parentheses; see image below. Can the reader find any of the other transersals?</span>
<p style="text-align:center;"><img src="https://sourceforge.net/p/latin-square-toolbox/wiki/The%20Latin%20Square%20Toolbox%20Wiki/attachment/order5_ls_transversal.png" width=40%" /></p>

<span style="font-size: 16px;"><strong>Example 5</strong>: The LSG generates an order-5 Latin square and counts the number of its transversals to obtain 15, which turns out to be the maximum transversal count for any order-5 Latin square. In this case, the LSG also explicitly lists the 15 transversals in ordered-triple form; see image below.</span><p style="text-align:center;"><img src="https://sourceforge.net/p/latin-square-toolbox/wiki/The%20Latin%20Square%20Toolbox%20Wiki/attachment/toolbox_lsg_v1-10_ss_p5_d1.png" width=80%" /></p>

<span style="font-size: 16px;">More specifically, the <em>number of transversals</em> in a Latin square is a <em>key</em> feature of interest when evaluating the computational security of a cryptographic system. The question regarding the existence of transversals in Latin squares that encode the Cayley tables of algebraic structures is far from being resolved and is an area of active investigation. It is known that counting the pairs of permutations over a finite field whose point-wise sum is also a permutation is equivalent to counting the transversals of a Latin square that encodes the Cayley table of the finite field's addition group.</span>

<span style="font-size: 16px;">Therefore, in order to build strong cryptographic systems, it is desirable to find Latin squares with <em>maximum transversal counts</em> and then use those to build such systems; in other words, when an algebraic structure passes certain "Latin square tests", it is a candidate for use in the construction of cryptographic systems that can be applied to this modern digital age. Indeed, Latin squares are elemental to cryptography and cyber security!</span>

<span style="font-size: 16px;">In the <a href="http://scholarworks.boisestate.edu/td/1223" target="_default">thesis</a>, we conjecture that prime order-p cyclic Latin squares and prime power order-p<sup>d</sup> super-symmetric Latin squares (i.e. generated by the LSG SS mode's recursive, self-similar lifting-and-merging algorithm) <em>may</em> have maximum transversal counts. We confirmed that our prediction is correct for 3 &le; <em>p</em><sup><em>d</em></sup> &le; 9. Is it possible to prove or disprove this conjecture for 9 &lt; <em>p</em><sup><em>d</em></sup>?</span>
<br>

<span style="font-size: 28px; font-weight: bold;">Installation</span>

<span style="font-size: 16px;">The Latin Square Toolbox is written in the Java programming language, so it should be compatible with systems that are equipped with the Java platform. </span>

<p style="text-indent: 10%; display:inline-block; font-size: 16px;"><strong>Step 0</strong>: Install the Java Runtime Environment (JRE) and the Java Development Kit (JDK). </p>
<p style="text-indent: 10%; display:inline-block; font-size: 16px;"><strong>Step 1</strong>:  Install <a href="https://maven.apache.org/" target="_default">Apache Maven</a> (to handle the dependencies).</span> </p>
<p style="text-indent: 10%; display:inline-block; font-size: 16px;"><strong>Step 2</strong>: Download the Latin Square Toolbox from either <a href="https://sourceforge.net/projects/latin-square-toolbox/" target="_default">SourceForge</a> or <a href="https://github.com/nathanoschmidt/latin-square-toolbox" target="_default">GitHub</a></p>
<p style="text-indent: 10%; display:inline-block; font-size: 16px;"><strong>Step 3</strong>: Once the download is complete, then use the command-line interface to nagivate to the Latin Square Toolbox's base directory. Note: If the toolbox is zipped and/or tarballed, then unzip and/or untar it first. :) </p>
<p style="text-indent: 10%; display:inline-block; font-size: 16px;"><strong>Step 4</strong>: To compile the Latin Square Toolbox, execute the build script for your operating system via the command-line interface.</span></p>
<p><span style="text-indent: 20%; display:inline-block; font-size: 16px;">0. For Linux execute: $  <em>./linux_build.sh</em></span>
<span style="text-indent: 20%; display:inline-block; font-size: 16px;">1. For Mac OS X execute: </span><span style="color: red; font-size: 16px;"><em> not yet implemented</em></span>
<span style="text-indent: 20%; display:inline-block; font-size: 16px;">2. For Windows execute: </span><span style="color: red; font-size: 16px;"><em> not yet implemented</em></span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;"> If all goes well, then the toolbox should be compiled and and ready to go! :D </span></p>

<p style="text-indent: 10%; display:inline-block; font-size: 16px;"><strong>Uninstall Step</strong>: To clean/remove the Latin Square Toolbox's compiled jars, Javadocs, and scripts, execute the clean script for your operating system via the command-line interface.</p>
<p><span style="text-indent: 20%; display:inline-block; font-size: 16px;">0. For Linux execute: $  <em>./linux_clean.sh</em></span>
<span style="text-indent: 20%; display:inline-block; font-size: 16px;">1. For Mac OS X execute: </span><span style="color: red; font-size: 16px;"><em> not yet implemented</em></span>
<span style="text-indent: 20%; display:inline-block; font-size: 16px;">2. For Windows execute: </span><span style="color: red; font-size: 16px;"><em> not yet implemented</em></span></p>
<br>

<span style="font-size: 28px; font-weight: bold;">Usage</span>

<p style="font-size: 20px;"><strong>Latin Square Generator Tool (LSG)</strong></p>
<span style="font-size: 16px;">In order to generate Latin squares, the general usage for the LSG is:</span>
<p style="text-align:center;"><img src="https://sourceforge.net/p/latin-square-toolbox/wiki/The%20Latin%20Square%20Toolbox%20Wiki/attachment/usage_lsg.png" width=100%" /></p>

<span style="font-size: 16px;"><strong>LSG Usage Example 0</strong>: To generate a data set with <em>all</em> order-5 Latin squares use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;"> $ <em>./lsg -m ds -n 5 -s 0 </em></span>
        
<span style="font-size: 16px;"><strong>LSG Usage Example 1</strong>: To generate a data set with 1 order-5 Latin square use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 1    </em></span>
        
<span style="font-size: 16px;"><strong>LSG Usage Example 2</strong>: To generate a data set with 60 order-5 Latin squares use:  </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 60  </em></span>

<span style="font-size: 16px;"><strong>LSG Usage Example 3</strong>: To generate a data set with 60 order-5 Latin squares via preloading use:  </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m dsp -n 5 -s 60  </em></span>
    
<span style="font-size: 16px;"><strong>LSG Usage Example 4</strong>: To generate a single prime order-5 cyclic Latin square use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ss -p 5 -d 1  </em></span>
    
<span style="font-size: 16px;"><strong>LSG Usage Example 5</strong>: To generate a single prime power order-3<sup>2</sup> super-symmetric Latin square use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ss -p 3 -d 2  </em></span>
 
<span style="font-size: 16px;"><strong>LSG Usage Example 6</strong>: To generate a single prime power order-3<sup>2</sup> super-symmetric Latin square and count its transversals use:  </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em> ./lsg -m ss -p 3 -d 2 -t  </em></span>
 
<span style="font-size: 16px;"><strong>LSG Usage Example 7</strong>: To generate a single prime power order-3<sup>2</sup> super-symmetric Latin square, count its transversals, and print its transversal list use:  </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ss -p 3 -d 2 -T  </em></span>

<span style="font-size: 16px;"><strong>LSG Usage Example 8</strong>: To generate a data set with 60 order-5 Latin squares and count the transversals for each use:  </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 60 -t  </em></span>
  
<span style="font-size: 16px;"><strong>LSG Usage Example 9</strong>: To generate a data set with 60 order-5 Latin squares, count the transversals for each, and print the transversal list for each use:  </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 60 -T  </em></span>
    
<span style="font-size: 16px;"><strong>LSG Usage Example 10</strong>: To generate a data set with 60 order-5 Latin squares, count the transversals for each, print the transversal list for each, and print the job report summary use:  </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 60 -T -j  </em></span>
    
<span style="font-size: 16px;"><strong>LSG Usage Example 11</strong>: To generate a data set with 60 order-5 Latin squares, count the transversals for each, print the transversal list for each, print each square in human-readable form (non-ordered-triple form), and print the job report summary use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 60 -T -j -r </em></span>
    
<span style="font-size: 16px;"><strong>LSG Usage Example 12</strong>: To generate a data set with 60 order-5 Latin squares, count the transversals for each, print the transversal list for each, print the transversal heat maps for each, and print the job report summary use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 60 -T -j -h </em></span>
<br>

<p style="font-size: 20px;"><strong>Latin Square Transversal Counter Tool (LSTC)</strong></p>
<span style="font-size: 16px;">In order to count the number of transversals in Latin squares stored in an input file (with the ordered-triple format), the general usage for the LSTC is:</span>
<p style="text-align:center;"><img src="https://sourceforge.net/p/latin-square-toolbox/wiki/The%20Latin%20Square%20Toolbox%20Wiki/attachment/usage_lstc.png" width=100%" /></p>

<span style="font-size: 16px;"><strong>Note</strong>: The LSG and LSTC both have the ability to count the transversals of Latin squares, but they differ in that the LSG can only count transversals "on the fly" as it generates each Latin square, whereas the LSTC counts the transversals of Latin squares that stored in an input file (with an ordered-triple format) containing the default redirected output of the LSG. </span>

<span style="font-size: 16px;"><strong>LSTC Usage Example 0</strong>: To generate a data set with <em>all</em> order-5 Latin squares with LSG and then count their transversals with LSTC use:  </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 0 &gt; output.txt </em> </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lstc -f output.txt -n 5 </em></span>
    
<span style="font-size: 16px;"><strong>LSTC Usage Example 1</strong>:  To generate a data set with <em>all</em> order-5 Latin squares with LSG and then count their transversals and print their transversal lists with LSTC use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">   $ <em>./lsg -m ds -n 5 -s 0 &gt; output.txt </em></span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lstc -f output.txt -n 5 -T </em></span>
    
<span style="font-size: 16px;"><strong>LSTC Usage Example 2</strong>:  To generate a data set with <em>all</em> order-5 Latin squares with LSG and then count their transversals and print each square in human-readable form (non-ordered-triple form) use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 0 &gt; output.txt </em> </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lstc -f output.txt -n 5 -T -r </em></span>
    
<span style="font-size: 16px;"><strong>LSTC Usage Example 3</strong>:  To generate a data set with <em>all</em> order-5 Latin squares with LSG and then count their transversals and print a job report summary with LSTC use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 0 &gt; output.txt </em> </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lstc -f output.txt -n 5 -j </em></span>

<span style="font-size: 16px;"><strong>LSTC Usage Example 4</strong>:  To generate a data set with <em>all</em> order-5 Latin squares with LSG and then count their transversals, print their transversal heat maps, and print a job report summary with LSTC use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 0 &gt; output.txt </em> </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lstc -f output.txt -n 5 -j -h  </em></span>
    
<span style="font-size: 16px;"><strong>LSTC Usage Example 5</strong>:  To generate a data set with <em>all</em> order-5 Latin squares with LSG and then count their transversals (but be "quiet" and not print each individual square along with its transversal count) and print a job report summary with LSTC use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lsg -m ds -n 5 -s 0 &gt; output.txt </em> </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lstc -f output.txt -n 5 -j -q </em></span>
<br>

<p style="font-size: 20px;"><strong>Latin Square Property Checker Tool (LSPC)</strong></p>
<span style="font-size: 16px;">In order to determine which squares stored in an input file (with the ordered-triple format) satisfy the Latin Square Property, the general usage for the LSPC is:</span>
<p style="text-align:center;"><img src="https://sourceforge.net/p/latin-square-toolbox/wiki/The%20Latin%20Square%20Toolbox%20Wiki/attachment/usage_lspc.png" width=100%" /></p>

<span style="font-size: 16px;"><strong>LSPC Usage Example 0</strong>: To determine which order-5 squares in a file named "squares.txt" are actually Latin squares use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lspc -f squares.txt -n 5 </em></span>

<span style="font-size: 16px;"><strong>LSPC Usage Example 1</strong>: To determine which order-5 squares in a file named "squares.txt" are actually Latin squares and print the job report summary use: </span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lspc -f squares.txt -n 5 -j </em></span>
    
<span style="font-size: 16px;"><strong>LSPC Usage Example 2</strong>: To determine which order-5 squares in a file named "squares.txt" are actually Latin squares, print the squares in human-readable form, and print the job report summary use:</span>
<span style="text-indent: 10%; display:inline-block; font-size: 16px;">    $ <em>./lspc -f squares.txt -n 5 -j -r </em></span>
<br>

<span style="font-size: 28px; font-weight: bold;">Additional Information</span>

<span style="font-size: 16px;">For more detailed information, we recommend that the reader see the Latin Square Toolbox's <a href="https://sourceforge.net/p/latin-square-toolbox/git/ci/master/tree/README" target="_default">README</a> and corresponding <a href="http://scholarworks.boisestate.edu/td/1223" target="_default">thesis</a>.</span>
<br>
# License
<span style="font-size: 16px;">&copy; 2017 Nathan O. Schmidt &lt;c0ldc4lcul4ti0n@gmail.com&gt;</span>
<span style="font-size: 16px;">&copy; 2017 Will Unger &lt;zomborg1@gmail.com&gt;</span>

<p style="font-size: 16px;">This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.</p>

<p style="font-size: 16px;">This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.</p>

<p style="font-size: 16px;">You should have received a copy of the GNU General Public License
along with this program.  If not, see <a href="http://www.gnu.org/licenses/" target="_default">http://www.gnu.org/licenses/</a>.</p>
*****************************************************************************************

[[members limit=20]]
[[download_button]]