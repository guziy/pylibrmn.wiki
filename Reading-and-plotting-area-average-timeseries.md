
This example reads monthly mean fields from an RPN file and plots the area-average timeseries. Thanks to Caio Ruman for providing the example code.

```python

# coding: utf-8


# In[2]:

from rpn.rpn import RPN


# In[3]:

path = "/glacier/caioruman/Data/Arctic_0.44d_18L_CanHR85/Multi_year_means/Arctic_0.44d_18L_CanHR85_1985-2013_multimean"


# In[4]:

r = RPN(path)


# In[5]:

r.get_list_of_varnames()


# In[6]:

pr = r.get_all_time_records_for_name(varname="PR")


# In[7]:

len(pr)


# In[10]:

sorted_dates = list(sorted(pr.keys()))


# In[19]:

area_mean = [pr[d].mean() * 24 * 60 * 60 * 1000 for d in sorted_dates]


# In[20]:

import matplotlib.pyplot as plt


# In[21]:

plt.plot(sorted_dates, area_mean)
plt.gcf().autofmt_xdate()
plt.grid()


```