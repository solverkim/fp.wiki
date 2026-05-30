<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns="http://www.w3.org/TR/REC-html40"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=PowerPoint.Slide>
<meta name=Generator content="Microsoft PowerPoint 15">
<style>
<!--tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
td
	{padding-top:1.0px;
	padding-right:1.0px;
	padding-left:1.0px;
	mso-ignore:padding;
	color:windowtext;
	font-size:18.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;}
.oa1
	{border:1.0pt solid white;
	background:#111827;
	mso-pattern:auto none;
	vertical-align:middle;
	padding-bottom:2.0pt;
	padding-left:6.0pt;
	padding-top:2.0pt;
	padding-right:4.0pt;}
.oa2
	{border:1.0pt solid white;
	vertical-align:middle;
	padding-bottom:2.0pt;
	padding-left:6.0pt;
	padding-top:2.0pt;
	padding-right:4.0pt;}
.oa3
	{border:1.0pt solid white;
	background:#F3F4F6;
	mso-pattern:auto none;
	vertical-align:middle;
	padding-bottom:2.0pt;
	padding-left:6.0pt;
	padding-top:2.0pt;
	padding-right:4.0pt;}
-->
</style>
</head>

<body>
<!--StartFragment-->


영역 | 한글 명칭 | CSS   식별자 | 담당 모듈
-- | -- | -- | --
상단① | DANA 내비게이션 바 | .dana-navbar | navbar.js
상단② | 최근 탭 바 | .dana-recent-tabs-wrapper › .dana-recent-tabs-bar | recent_tabs.js
상단③ | 페이지 헤더 | .page-head | Frappe + dana sticky 패치
상단④ | 스텝퍼 | .dana-form-stepper | stepper.js
본문 | 섹션   / 컬럼 / 필드 | .form-section · .form-column · .frappe-control | section_expander · input_sizer
본문 | 자식   테이블 + 검색/합계 | .form-grid · .dfv-child-search · .dfv-child-summary | child_table_search/summary.js
본문 | 행   편집기 / freeze | .form-in-grid · .grid-row-open · .modal-backdrop.grid-form | Frappe + dana_erp.source.css
우측 | 합계   요약 사이드바 | .dana-form-sidebar › .dfv-sum-card › .dfv-sum-row | summary_sidebar.js
우측 | (편집) 네이티브 사이드바/타임라인 | .form-sidebar · .timeline | form_timeline_to_sidebar.js
전역 | 폼   컨트롤러 / 본문 마운트 | body.dana-form-mounted-<doctype> | core.js (FormController)



<!--EndFragment-->
</body>

</html>
