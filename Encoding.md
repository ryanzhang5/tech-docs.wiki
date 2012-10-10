for get

new String(request.getParameter("userName").getBytes("iso8859-1"),"utf-8")  works

or 

URIEncoding="utf-8"  then request.getParameter("userName") works

request.setCharacterEncoding("utf-8"); only process post

useBodyEncodingForURI="true"  we can use request.setCharacterEncoding("utf-8") to process both get and post

//set MIME type and the character set of the response

<%@ page contentType="text/html;charset=utf-8" %>

//defines the characer encoding for the jsp page.default is that specified in the contentType attriute or "ISO-8859-1",if none was specified there.

<%@ page language="java" pageEncoding="utf-8" %>




----------------------------------for mysql--------------------------------------

(1)hibernate
		<property name="url" value="jdbc:mysql://localhost:3306/hduo?useUnicode=true&amp;characterEncoding=utf8" /> 

(2)charset and collation of table and row should be utf8 and utf8_bin

sql may be 
CREATE TABLE `hduo`.`client` (
  `id` INTEGER UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(90) CHARACTER SET utf8 COLLATE utf8_bin,
  `store_name` VARCHAR(90) CHARACTER SET utf8 COLLATE utf8_bin,
  `address` VARCHAR(90) CHARACTER SET utf8 COLLATE utf8_bin,
  `mobile_phone` VARCHAR(45),
  `desk_phone` VARCHAR(45),
  PRIMARY KEY (`id`)
)
ENGINE = InnoDB
CHARACTER SET utf8 COLLATE utf8_bin;

