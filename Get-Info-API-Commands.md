**GET /info/{item}** 

Items:

        InfoAltitude          Info = "**altitude**"
	InfoLTT               Info = "**ltt**"
	InfoBrighterMagLimit  Info = "**browse_bml**"
	InfoCurrentDate       Info = "**current_date**"
	InfoClockFmt12        Info = "**clock_12**"
	InfoDeclination       Info = "**declination**"
	InfoClockFmt24        Info = "**clock_24**"
	InfoSelectedTargetDec Info = "**sel_target_dec**"
	InfoFieldDiameter     Info = "**field_diameter**"
	InfoFainterMagLimit   Info = "**fainter_mag_limit**"
	InfoUTCOffset         Info = "**utc_offset**"
	InfoCurrentSiteLong   Info = "**current_site_long**"
	InfoHighLimit         Info = "**high_limit**"
	InfoLocalTime24h      Info = "**local_time_24h**"
	InfoLargerSizeLimit   Info = "**larger_size_limit**"
	InfoLowerSizeLimit    Info = "**lower_size_limit**"
	InfoMinimumQuality    Info = "**minimum_find_quality**"
	InfoRA                Info = "**ra**"
	InfoCurrentTargetRA   Info = "**sel_target_ra**"
	InfoSiderealTime      Info = "**sidereal_time**"
	InfoSmallerSizeLimit  Info = "**smaller_size_limit**"
	InfoTrackingRate      Info = "**tracking_rate**"
	InfoCurrentSiteLat    Info = "**current_site_lat**"
	InfoFirmwareDate      Info = "**firmware_date**"
	InfoFirmwareVersion   Info = "**firmware_version**"
	InfoProductName       Info = "**product_name**"
	InfoFirmwareTime      Info = "**firmware_time**"
	InfoDeepsky           Info = "**deepsky**"
	InfoAzimuth           Info = "**azimuth**"

To get RA is:

`curl http:localhost:8000/info/ra`