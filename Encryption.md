* Creating AES 256 encrypted 7zip file  
  * Archive and encrypt:  
`$ 7za a -tzip -p{passwordhere} -mem=AES256 {nameofarchivefile.zip} {file1toarchive} {file2toarchive} ...`  
  
  * Uncompress and decrypt:  
`$ 7za e secure.zip`