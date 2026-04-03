# CSS Variables Template — Chợ Tốt Design System

Copy this complete `:root` + vertical override block into HTML prototypes.

```css
:root {
  /* === Brand (GDS default) === */
  --brand: #FFD400;
  --text-brand: #CC8F00;
  --icon-brand: #FFBA00;
  --text-on-background: #222222;
  --icon-on-background: #222222;
  --background-brand: #FFD400;
  --background-brand-light: #FFF8D6;
  --border-brand: #FFD400;
  --border-active: #FFD400;
  --button-primary: #FFD400;
  --button-secondary: #FFF8D6;
  --button-appwrapper: #FFD400;
  --interaction-brand-hover: #FFE884;
  --interaction-brand-pressed: #FFC800;
  --interaction-brand-light-hover: #FFF8D6;
  --interaction-brand-light-pressed: #FFE884;

  /* === Shared (same all verticals) === */
  --background-primary: #FFFFFF;
  --background-app: #F7F7F7;
  --background-secondary: #F4F4F4;
  --background-tertiary: #E8E8E8;
  --background-disable: #C0C0C0;
  --background-appwrapper: #FFD400;
  --background-chotot: #FFD400;
  --background-info: #306BD9;
  --background-error: #F0325E;
  --background-success: #12A154;
  --background-warning: #FB7328;
  --background-inverted: #222222;
  --background-overlay: #22222280;
  --background-overlay-inverted: #FFFFFF1A;
  --background-error-light: #FEEBEF;
  --background-info-light: #F2F6FC;
  --background-success-light: #ECF9F1;
  --background-warning-light: #FFF4EC;

  --text-primary: #222222;
  --text-secondary: #595959;
  --text-tertiary: #8C8C8C;
  --text-link: #306BD9;
  --text-error: #F0325E;
  --text-success: #12A154;
  --text-info: #306BD9;
  --text-warning: #FB7328;
  --text-chotot: #FFD400;
  --text-disabled: #C0C0C0;
  --text-blank: #FFFFFF;
  --text-overlay: #FFFFFFBF;
  --text-overlay-secondary: #FFFFFF80;

  --icon-primary: #222222;
  --icon-secondary: #595959;
  --icon-tertiary: #8C8C8C;
  --icon-chotot: #FFBA00;
  --icon-chotot-bold: #CC8F00;
  --icon-blank: #FFFFFF;
  --icon-info: #306BD9;
  --icon-success: #12A154;
  --icon-error: #F0325E;
  --icon-warning: #FB7328;
  --icon-disabled: #C0C0C0;

  --border-divider: #F4F4F4;
  --border-thin: #E8E8E8;
  --border-overlay: #FFFFFF80;
  --border-regular: #DDDDDD;
  --border-bold: #8C8C8C;
  --border-blank: #FFFFFF;
  --border-black: #222222;
  --border-info: #306BD9;
  --border-success: #12A154;
  --border-error: #F0325E;
  --border-warning: #FB7328;
  --border-disabled: #C0C0C0;

  --button-info: #306BD9;
  --button-success: #12A154;
  --button-error: #F0325E;
  --button-chotot: #FFD400;
  --button-blank: #FFFFFF;
  --button-disabled: #C0C0C0;
  --button-neutral: #222222;
  --button-tonal-success: #ECF9F1;
  --button-tonal-error: #FEEBEF;
  --button-tonal-info: #F2F6FC;
  --button-tonal-neutral: #F4F4F4;

  --interaction-primary-hover: #F4F4F4;
  --interaction-chotot-hover: #FFE884;
  --interaction-chotot-pressed: #FFC800;
  --interaction-error-hover: #F35B7E;
  --interaction-error-pressed: #CB294E;
  --interaction-info-hover: #548AF0;
  --interaction-info-pressed: #1952BA;
  --interaction-success-hover: #26C06E;
  --interaction-success-pressed: #108446;
  --interaction-warning-hover: #FFA97B;
  --interaction-warning-pressed: #E16725;
  --interaction-neutral-hover: #595959;
  --interaction-neutral-pressed: #404040;
  --interaction-error-light-hover: #FCD6DF;
  --interaction-error-light-pressed: #FBC2CF;
  --interaction-info-light-hover: #E4ECFB;
  --interaction-info-light-pressed: #CADBF7;
  --interaction-success-light-hover: #D9F2E4;
  --interaction-success-light-pressed: #ABE7C5;
  --interaction-warning-light-hover: #FFE4D5;
  --interaction-warning-light-pressed: #FFCEB4;
  --interaction-neutral-light-hover: #E8E8E8;
  --interaction-neutral-light-pressed: #DDDDDD;

  --skeleton-background: #F4F4F4;
  --skeleton-item: #E8E8E8;

  --text-link-decoration: #24A3A3;
}

/* === Vertical Overrides === */

.vertical-gds {
  /* Default — no overrides needed */
}

.vertical-pty {
  --brand: #FA6819;
  --text-brand: #FA6819;
  --icon-brand: #FA6819;
  --text-on-background: #FFFFFF;
  --icon-on-background: #FFFFFF;
  --background-brand: #FA6819;
  --background-brand-light: #FFF1E3;
  --border-brand: #FA6819;
  --border-active: #FA6819;
  --button-primary: #FA6819;
  --button-secondary: #FFF1E3;
  --button-appwrapper: #FA6819;
  --interaction-brand-hover: #FB7328;
  --interaction-brand-pressed: #D14200;
  --interaction-brand-light-hover: #FFE5CF;
  --interaction-brand-light-pressed: #FFCFAB;
}

.vertical-job {
  --brand: #306BD9;
  --text-brand: #306BD9;
  --icon-brand: #306BD9;
  --text-on-background: #FFFFFF;
  --icon-on-background: #FFFFFF;
  --background-brand: #306BD9;
  --background-brand-light: #F2F6FC;
  --border-brand: #306BD9;
  --border-active: #306BD9;
  --button-primary: #306BD9;
  --button-secondary: #F2F6FC;
  --button-appwrapper: #306BD9;
  --interaction-brand-hover: #548AF0;
  --interaction-brand-pressed: #1952BA;
  --interaction-brand-light-hover: #E4ECFB;
  --interaction-brand-light-pressed: #CADBF7;
}

.vertical-veh {
  /* Same brand as GDS, no overrides needed */
}
```

## Typography Utility Classes

```css
.body-annotation { font-size: 10px; font-weight: 400; line-height: 16px; }
.body-caption { font-size: 12px; font-weight: 400; line-height: 18px; }
.body-section { font-size: 14px; font-weight: 400; line-height: 20px; }
.body-page { font-size: 16px; font-weight: 400; line-height: 24px; }
.display-section { font-size: 24px; font-weight: 600; line-height: 32px; }
.display-page { font-size: 32px; font-weight: 600; line-height: 40px; }
.header-caption { font-size: 14px; font-weight: 600; line-height: 20px; }
.header-section { font-size: 16px; font-weight: 600; line-height: 24px; }
.header-page { font-size: 20px; font-weight: 600; line-height: 28px; }
.label-annotation { font-size: 10px; font-weight: 700; line-height: 16px; }
.label-caption { font-size: 12px; font-weight: 700; line-height: 18px; }
.label-section { font-size: 14px; font-weight: 700; line-height: 20px; }
.label-page { font-size: 16px; font-weight: 700; line-height: 24px; }
.tagline-footext { font-size: 10px; font-weight: 500; line-height: 16px; }
.tagline-annotation { font-size: 12px; font-weight: 500; line-height: 18px; }
.tagline-caption { font-size: 14px; font-weight: 500; line-height: 20px; }
.tagline-section { font-size: 16px; font-weight: 500; line-height: 20px; }
```
