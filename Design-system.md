{
  "designSystem": {
    "name": "Coinbase-inspired iOS Light",
    "version": "1.0",
    "style": {
      "mood": "clean, minimalist, data-focused",
      "visualLanguage": [
        "ample white space",
        "rounded corners (pill shapes on inputs/buttons)",
        "subtle shadows",
        "monochrome iconography with single-color accents",
        "large, bold headline numerics",
        "secondary text in medium gray"
      ]
    }
  },
  "tokens": {
    "colors": {
      "background": "#FFFFFF",
      "surface": "#F7F8FA",
      "primary": "#1570EF",
      "accent": "#0052FF",
      "textPrimary": "#111827",
      "textSecondary": "#6B7280",
      "icon": "#374151",
      "iconSecondary": "#9CA3AF",
      "error": "#EF4444",
      "chartLine": "#0052FF",
      "chartFill": "rgba(0, 82, 255, 0.1)",
      "calloutBackground": "#F0F2F5"
    },
    "typography": {
      "headlineLarge": {
        "fontFamily": "SF Pro Display",
        "fontWeight": "700",
        "fontSize": 34,
        "lineHeight": 41
      },
      "headlineMedium": {
        "fontFamily": "SF Pro Display",
        "fontWeight": "600",
        "fontSize": 28,
        "lineHeight": 34
      },
      "bodyLarge": {
        "fontFamily": "SF Pro Text",
        "fontWeight": "400",
        "fontSize": 17,
        "lineHeight": 22
      },
      "bodyMedium": {
        "fontFamily": "SF Pro Text",
        "fontWeight": "400",
        "fontSize": 15,
        "lineHeight": 20
      },
      "bodySmall": {
        "fontFamily": "SF Pro Text",
        "fontWeight": "400",
        "fontSize": 13,
        "lineHeight": 18
      },
      "caption": {
        "fontFamily": "SF Pro Text",
        "fontWeight": "400",
        "fontSize": 12,
        "lineHeight": 16
      },
      "button": {
        "fontFamily": "SF Pro Text",
        "fontWeight": "600",
        "fontSize": 17,
        "lineHeight": 22
      }
    },
    "spacing": {
      "xs": 4,
      "sm": 8,
      "md": 16,
      "lg": 24,
      "xl": 32
    },
    "radii": {
      "small": 4,
      "default": 8,
      "large": 16,
      "pill": 9999
    },
    "shadows": {
      "card": {
        "shadowColor": "rgba(0, 0, 0, 0.05)",
        "shadowOffset": { "width": 0, "height": 2 },
        "shadowRadius": 4,
        "shadowOpacity": 1
      }
    },
    "iconSizes": {
      "small": 16,
      "medium": 24,
      "large": 32
    }
  },
  "components": {
    "NavBar": {
      "height": 44,
      "backgroundColor": "transparent",
      "paddingHorizontal": "sm",
      "titleStyle": "headlineMedium",
      "iconColor": "icon",
      "statusBarStyle": "dark-content"
    },
    "SearchBar": {
      "height": 36,
      "backgroundColor": "surface",
      "borderRadius": "pill",
      "paddingHorizontal": "md",
      "placeholderStyle": {
        "typography": "bodyMedium",
        "color": "textSecondary"
      },
      "iconColor": "iconSecondary"
    },
    "Card": {
      "backgroundColor": "background",
      "borderRadius": "default",
      "padding": "md",
      "shadow": "card"
    },
    "CalloutBanner": {
      "backgroundColor": "calloutBackground",
      "borderRadius": "default",
      "padding": "md",
      "iconContainer": {
        "size": 40,
        "backgroundColor": "surface",
        "borderRadius": "default",
        "align": "center"
      },
      "titleStyle": "bodyLarge",
      "bodyStyle": "bodySmall"
    },
    "Button": {
      "primary": {
        "backgroundColor": "accent",
        "textColor": "background",
        "height": 44,
        "borderRadius": "pill",
        "typography": "button"
      },
      "secondary": {
        "backgroundColor": "surface",
        "textColor": "textPrimary",
        "height": 44,
        "borderRadius": "pill",
        "typography": "button"
      }
    },
    "TabBar": {
      "height": 49,
      "backgroundColor": "background",
      "iconColorActive": "primary",
      "iconColorInactive": "iconSecondary",
      "labelStyle": "caption",
      "shadow": "card"
    },
    "PortfolioSummary": {
      "headlineStyle": "headlineLarge",
      "subheadingStyle": "bodyMedium",
      "chart": {
        "lineColor": "chartLine",
        "fillColor": "chartFill",
        "lineWidth": 2,
        "pointRadius": 0,
        "grid": false
      }
    },
    "ListItem": {
      "height": 56,
      "paddingHorizontal": "md",
      "iconSize": "medium",
      "titleStyle": "bodyLarge",
      "subtitleStyle": "bodySmall",
      "accessoryIconColor": "iconSecondary",
      "separatorColor": "surface"
    }
  }
}

