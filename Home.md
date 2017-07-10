&lt;script&gt;
//&lt;[[CDATA[



$(document).ready(function(){{
	
	$("#CPHBody_Lease_tbAmount").blur(function(){{
		
		
		 
 var x = $(this).val();
  if (isNaN(x)) 
  {{
    alert("Please enter a valid amount for Total Value of Lease.");
	$(this).val("0");
	
    return false;
  }}
  
  else
  {{
	  
	  $(this).val(Math.round($(this).val()));
	  
  }}
 
 
		
	}});
	
	
	
	$("#CPHBody_Lease_tbPreTaxLease").blur(function(){{
		
		var x = $(this).val();
  if (isNaN(x)) 
  {{
    alert("Please enter a valid amount for Monthly Pre Tax Lease Amount.");
	$(this).val("0");
	
    return false;
  }}
  
  else
  {{
	  
	  $(this).val(Math.round($(this).val()));
	  
  }}
		
		
		
	}});
	
	
	$("#CPHBody_Lease_tbPostTaxLease").blur(function(){{
		
				var x = $(this).val();
  if (isNaN(x)) 
  {{
    alert("Please enter a valid amount for Monthly Post Tax Lease Amount.");
	$(this).val("0");
	
    return false;
  }}
  
  else
  {{
	  
	  $(this).val(Math.round($(this).val()));
	  
  }}
		
	}});
	
	
	
	
	
}});

&lt;/script&gt;