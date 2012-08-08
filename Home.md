## Introduction
The FreePBX Trunk Balancing module can be used to limit usage of FreePBX trunks after defined thresholds have been exceeded or to balance usage over multiple trunks.  This module is used primarily to help users create a "least-expense" route environment. It can also balance the load on multiple outbound trunk by applying a ratio factor.

## Dependencies
All versions of this module require FreePBX version 2.6 or later.  Versions 0.0.4.3 and earlier are not compatible with FreePBX 2.10.  Version 0.0.4.2 and earlier can only operate on SIP and IAX trunks.  Version 0.0.4.3 introduced limited support for balancing DAHDI trunks.  In this version only DAHDI trunks defined by DAHDI channel can be controlled, DAHDI trunks that refer to a DAHDI group is not supported.  Balancing of DUNDI and ENUM trunks is not supported in any version up to 0.0.4.3.

### [[Using-the-Module]]

### [[Technical]]