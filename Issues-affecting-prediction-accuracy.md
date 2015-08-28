There are some potential problems that will affect the prediction accuracy of this tool, related to how students write their responses.

__Spelling mistakes__  
This code relies on word and phrase frequency to describe and classify input text. A misspelled word will create a new column in the document term matrix, and if the correctly spelled word is used in the classification tree, a report with a misspelled word will be classified incorrectly.

__British vs. American Spelling__  
Similar to the issue of spelling mistakes, the British and American spellings of words (e.g. colour vs. colour) will be in different columns of the document term matrix, though they are the same word.

__Abbreviations or Acronyms__  
Again, an abbreviation or a word will create a separate column in the document term matrix from the actual word(e.g. advant. vs advantage).