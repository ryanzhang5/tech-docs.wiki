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
