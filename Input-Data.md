Files used in this app:

__DSA samples__  
Text files of the DSA samples are in a folder within the project directory called "DSA_samples". Files are in .txt format and are named following the convention: *DSA_####.txt*, where the number is the identifier that matches a score on the spreadsheet. This format is important, because this code removes the first 4 characters, and the last four(i.e. the file extension, .txt).

__DSA Scores.csv__  
Spreadsheet of marks in all DSA rubric categories. ID column must match the number in the file name of the corresponding text.

Headers of scores file:

<table>
<tr>
<td>ID</td> <td>PD</td> <td>PD_tools</td> <td>CD</td> <td>CD_tools</td> <td>Pre_Design</td> <td>Pre_Design_tools</td> <td>DD</td> <td>DD_tools</td> <td>Validation</td> <td>Implementation</td> <td>Process</td>
</tr>
</table>