- CID (固定產生)

## Must Metadata

- Book Title --> must

- Creator/Author --> must

最多三組

Format

    <dc:creator id="creator01">*中文名字*</dc:creator>
    <meta refines="#creator01" property="alternate-script" xml:lang="en">*英文名字*</meta>
    <meta refines="#creator01" property="role" scheme="marc:relators">aut</meta> 

roles

    aut  Author 作者
    trl  Translator 譯者
    ill  illustrator 插畫

- Release/print/update Date  --> timestamp

     dcterms:modified YYYY-MM-DDThh:mm:ssZ

-  ISBN  --> must 

    未輸入： urn:uuid:xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx - 

    輸入後： urn:isbn:9572956728173

- Language --> must

    繁體中文 zh-Hant-TW

    簡體中文 zh-Hans-CN

- Publisher  --> must

## Option Metadata

- Description  --> option
- Rights  --> option
- Subject  --> option

## Delete Metadata

- Source  --> delete
- Relation  --> delete
- Type --> delete
- Coverage --> delete
- Format  --> delete

固定值：application/epub+zip

