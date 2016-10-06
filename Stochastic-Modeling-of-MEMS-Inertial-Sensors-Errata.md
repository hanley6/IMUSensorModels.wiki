# Introduction
We rely on [1] for developing our stochastic model of any IMU sensor. There appear to be, however, several errors in this paper. We list these errors here along with solutions to them that have been incorporated into the IMU Sensor Model repository.

# Errata

(1) Equation 6 in the paper is listed as: 

![eq6](https://cloud.githubusercontent.com/assets/17171944/19140389/4c743940-8b52-11e6-8308-60467b9eb572.JPG)

We believe this is an error. The equation should actually be:

![eq6rev](https://cloud.githubusercontent.com/assets/17171944/19140396/619e9ebe-8b52-11e6-8202-7270ac5e8217.JPG)

(2) In Equation 9, the definition of ![image](https://cloud.githubusercontent.com/assets/17171944/19140452/fe9d9d46-8b52-11e6-937e-bdf99adf19eb.png)
 is never stated. We define this term as:

![image](https://cloud.githubusercontent.com/assets/17171944/19140444/e42bc938-8b52-11e6-9808-6abc7b76a841.png)

# References
[1] P. Petkov and T. Slavov. "Stochastic Modeling of MEMS Inertial Sensors." Cybernetics and Information Technologies. Vol. 10. No. 2. pp. 31-40. 2010.