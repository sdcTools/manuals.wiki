***1.1 Preface***

This is the user's manual for τ-ARGUS version 4.1. τ-ARGUS is a software tool 
designed to assist a data protector in producing safe tables. This manual describes
the first Open Source version of τ-ARGUS. After a long history of development at
Statistics Netherlands (CBS) as closed software, CBS has decided to convert
τ-ARGUS towards Open Source. This process coincides with the formal retirement
of the main developer, Anco Hundepool. With the financial support of Eurostat we
have been able to do this transformation and we hope that the future of τ-ARGUS is
secured. The main aim of this transition project was to port the current (version
3.5) of τ-ARGUS to an open environment. So this version 4.1 does not contain many
new extensions. The whole user-interface has been rewritten in JAVA, replacing the
old Visual Basic version. The aim of this transition is to be in an open environment
and also be platform independent. So also a UNIX version is possible now.

Nevertheless with respect to the previous release of τ-ARGUS we have made a few
steps forward, and τ-ARGUS now has facilities to protect tables via Controlled
Tabular Adjustment (CTA). These routines for this have been developed by Jordi
Castro of the Polytechnic University of Catalonia.

We have also added the option to use a free open solver in addition to the classical
commercial solvers like  CPLEX  and Xpress. However we expect that these
commercial solvers are still very much needed, when we want to protect large
serious tables.

The purpose of τ-ARGUS is to protect tables against the risk of disclosure, i.e. the
accidental or deliberate disclosure of information related to individuals from a
statistical table. This is achieved by modifying the table so that it contains less
detailed information. τ-ARGUS allows for several modifications of a table: a table
can be redesigned, meaning that rows and columns can be combined; sensitive
cells can be suppressed and additional cells to protect these can be found in some
optimum way (secondary cell suppression). Also rounding and CTA can be used to
protect sensitive tables.

The purpose of the present manual is to give a potential user enough information so
that he can understand the general principles on which τ-ARGUS is based, and also
allow him to use the package. So it contains both general background information
and detailed program information. For a more in-depth theoretical background we
refer to the handbook [“Statistical Disclosure Control”](http://eu.wiley.com/WileyCDA/WileyTitle/productCd-1119978157.html) by Anco Hundepool, Josep
Domingo-Ferrer, Luisa Franconi, Sarah Giessing, Eric Schulte Nordholt, Keith
Spicer and Peter-Paul de Wolf (ISBN: 978-1-119-97815-2, Wiley, 2012.

microdata - μ-ARGUS - has been developed, which is the twin brother of τ-ARGUS. <sup>\[[1](#footnote1)\]</sup>
τ-ARGUS is one of a twin set of disclosure control packages. For the protection of
Also μ-ARGUS has been ported to Open Source. 

<a name=footnote1></a>\[1\] See Anco Hundepool et al., 2014, μ-ARGUS version 5.1 user’s manual, Statistics Netherlands, The Hague, The
Netherlands.
