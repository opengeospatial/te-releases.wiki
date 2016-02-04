Release Notes 201601 Release


TEAM ENGINE 4.5
----------------------
- [resources] Merge [PR #145](https://github.com/opengeospatial/teamengine/pull/145): 
  Update style sheet that displays WMS client test results
- [core] Resolve [#138](https://github.com/opengeospatial/teamengine/issues/138): 
  Add support for XML Schema 1.1
- [spi] Resolve [#139](https://github.com/opengeospatial/teamengine/issues/139): 
  Move supporting JAX-RS classes to WMS 1.3 client test suite
- [spi] Resolve [#127](https://github.com/opengeospatial/teamengine/issues/127): 
  Improve TestNG report (test descriptions)
- Update site documentation (TestNG cookbook)


CSW 2.0.2 revision 1.15
--------------------------
- [#7](https://github.com/opengeospatial/ets-csw202/issues/7) - Test 19.1 PropertyIsLike should match case by default in GetRecords filter
- [#4](https://github.com/opengeospatial/ets-csw202/issues/4) - Clarified assertion in csw:csw-2.0.2-GetCapabilities-tc7.2

KML 2.2 revision 1.12 
----------------------------
- Fix [issue #7](https://github.com/opengeospatial/ets-kml22/issues/7) - Incorrect assertion in verifyLookAt test (altitudeMode check)
- Fix [issue #6](https://github.com/opengeospatial/ets-kml22/issues/6): Redirects to 'https' endpoints are not followed
- Update dependencies
- Adopt new CITE versioning scheme


Sensor Things API revision 0.3
---------------------------------

- Add more tests to "A.2 Filtering Extension" and "A.1 Sensing Core" conformance classes.
- Clean the code and complete the API doc.

WCS 1.1 revision 1.6 
------------------------

- [#7](https://github.com/opengeospatial/ets-wcs11/issues/7) - Error - cannot find declaration of element Capabilities


WCS 2.0 revision 1.9
------------------------
  - [#10](https://github.com/opengeospatial/ets-wcs20/issues/10) - Test wcs2:get-kvp-core-req42 in GetCoverage.xml always fail
  - [#9](https://github.com/opengeospatial/ets-wcs20/issues/9) - Wrong version of OWS in WCS GetCapabilities request
  - [#8](https://github.com/opengeospatial/ets-wcs20/issues/8) - URL encoding of '+' character in GetCoverage request
  - [#12](https://github.com/opengeospatial/ets-wcs20/issues/12) - Fixed version metadata in GetCapabilities Post requests
  - [#7](https://github.com/opengeospatial/ets-wcs20/issues/7) - PNG not being parsing with ImageParser - Test wcs2:get-proc-req8-10

WMS 1.3 revision 1.16
-----------------------
- [#19](https://github.com/opengeospatial/ets-wms13/issues/19) - Invalid function calls in time:main
- [#7](https://github.com/opengeospatial/ets-wms13/issues/7) - image/png8 and image/png24 are not valid iana media types

WMS Client 1.3 revision 1.2
--------------------------------

  - [#20](https://github.com/opengeospatial/ets-wms-client13/issues/20) - Modify REST endpoints for default web config
  - [#19](https://github.com/opengeospatial/ets-wms-client13/issues/19) - Update reference implementation links
  - [#18](https://github.com/opengeospatial/ets-wms-client13/issues/18) - Move JAX-RS resources from `teamenegine-spi` module