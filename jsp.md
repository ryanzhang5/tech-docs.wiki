If the class and beanName attributes are not specified the
object must be present in the given scope.
***
<jsp:useBean id="customer" class="coreservlets.Customer" scope="request"/>

  coreservlets.Customer customer = null;
      customer = (coreservlets.Customer) _jspx_page_context.getAttribute("customer", javax.servlet.jsp.PageContext.REQUEST_SCOPE);
      if (customer == null){
        customer = new coreservlets.Customer();
        _jspx_page_context.setAttribute("customer", customer, javax.servlet.jsp.PageContext.REQUEST_SCOPE);
      }


***
<jsp:useBean id="customer" type="coreservlets.Customer" scope="request"/>


      coreservlets.Customer customer = null;
      customer = (coreservlets.Customer) _jspx_page_context.getAttribute("customer", javax.servlet.jsp.PageContext.REQUEST_SCOPE);
      if (customer == null){
        throw new java.lang.InstantiationException("bean customer not found within scope");
      }


***

		<jsp:useBean id="customer" beanName="mybeanname" type="coreservlets.Customer" scope="request"/>


      coreservlets.Customer customer = null;
      customer = (coreservlets.Customer) _jspx_page_context.getAttribute("customer", javax.servlet.jsp.PageContext.REQUEST_SCOPE);
      if (customer == null){
        try {
          customer = (coreservlets.Customer) java.beans.Beans.instantiate(this.getClass().getClassLoader(), "mybeanname");
        } catch (java.lang.ClassNotFoundException exc) {
          throw new InstantiationException(exc.getMessage());
        } catch (java.lang.Exception exc) {
          throw new javax.servlet.ServletException("Cannot create bean of class " + "mybeanname", exc);
        }
        _jspx_page_context.setAttribute("customer", customer, javax.servlet.jsp.PageContext.REQUEST_SCOPE);
      }
